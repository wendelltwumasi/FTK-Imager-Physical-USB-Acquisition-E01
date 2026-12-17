# Digital Forensics Lab 1 — Physical USB Drive Acquisition (`ICDFA USB-001`)

**Case Number:** `ICDFA USB-001`  
**Evidence Number:** `EV-001`  
**Examiner:** Wendell Twumasi  
**Acquisition Tool:** Exterro FTK Imager `8.3.1.6`  
**Target Media:** Seagate Expansion `111.79 GB` USB Drive (`\\.\PHYSICALDRIVE1`, S/N: `2HC015KJ`)  
**Output Format:** Expert Witness Format (`.E01`), Compression Level `6`, Fragment Size `1500 MB` (`51` segments + `1` summary log)  

---

## 1. Case & Evidence Overview

This lab covers a physical bit-for-bit forensic image acquisition of the Seagate Expansion USB drive (`\\.\PHYSICALDRIVE1`, volumes `F:`, `G:`, `H:`; non-lab data cleared) containing the verification artifact `wendell_twumasi.txt`. Acquisition and post-imaging verification were performed using **Exterro FTK Imager 8.3.1.6** after initial attempts to hash `\\.\PHYSICALDRIVE1` directly via PowerShell (`.NET ComputeHash`) encountered persistent I/O device timeouts.

---

## 2. Acquisition Workstation & Source Media Specifications

### 2.1 Forensic Workstation (`JUMBO`)
- **Operating System:** Windows 11 Pro (`Microsoft Windows 6.3.22631.6199`, OS build `6.3.22631`)
- **Processor:** Intel(R) Core(TM) i5-4310U CPU @ 2.00GHz
- **Installed RAM:** `8 GB`

### 2.2 Source Media (`\\.\PHYSICALDRIVE1`)
- **Source Type:** Physical (`\\.\PHYSICALDRIVE1`)
- **Drive Model:** Seagate Expansion SCSI Disk Device
- **Serial Number:** `2HC015KJ`
- **Interface Type:** SCSI (`Removable Drive: False`)
- **Source Data Size:** `114,473 MB` (`~111.79 GB`)
- **Sector Geometry:** `512` bytes/sector | `234,441,647` sectors | `14,593` Cylinders | `255` Tracks/Cylinder | `63` Sectors/Track

---

## 3. Acquisition Timeline & Output Details

- **Destination Path:** `E:\FTK_Forensic_Image\usb_evidence_wendell`
- **Image Segments:** `51` segments (`usb_evidence_wendell.E01` through `usb_evidence_wendell.E51`) + `1` summary log (`usb_evidence_wendell.E01.txt`) = `52` items total
- **Acquisition Window:** `2026-12-17T04:40:30Z` (`Thu Dec 17 04:40:30 2026`) to `2026-12-17T05:43:23Z` (`Thu Dec 17 05:43:23 2026`)
- **Verification Window:** `2026-12-17T05:43:37Z` (`Thu Dec 17 05:43:37 2026`) to `2026-12-17T06:17:38Z` (`Thu Dec 17 06:17:38 2026`)

---

## 4. Cryptographic Hash Verification

Acquisition and automated post-imaging verification completed with **zero bad blocks**.

| Hash Algorithm | Computed Hash | Stored Verification Hash | Report Hash | Status |
| :--- | :--- | :--- | :--- | :--- |
| **MD5** | `76bd4c9e97f647767f4849e38edfaf55` | `76bd4c9e97f647767f4849e38edfaf55` | `76bd4c9e97f647767f4849e38edfaf55` | Match / Verified |
| **SHA1** | `962ad72e19d25ab54b4658675bf77812f87aa435` | `962ad72e19d25ab54b4658675bf77812f87aa435` | `962ad72e19d25ab54b4658675bf77812f87aa435` | Match / Verified |

- **Bad Blocks List:** No bad blocks found in image.

---

## 5. Evidence Validation Inside Acquired Image

To verify readability and integrity of the acquired `.E01` image, `E:\FTK_Forensic_Image\usb_evidence_wendell.E01` was added back into FTK Imager in read-only mode (`File > Add Evidence Item... > Image File`):

- **File Path:** `usb_evidence_wendell.E01/Partition 5 [33032MB]/YAW [NTFS]/[root]/wendell_twumasi.txt`
- **File Size:** `121` bytes (`1 KB`)
- **Verified Content:** `"This file (wendell_twumasi.txt) was created by Wendell Twumasi as part of the USB Image Acquisition practical assignment."`

---

## 6. Conclusion

The physical bit-for-bit E01 acquisition of the Seagate Expansion drive (`\\.\PHYSICALDRIVE1`, S/N: `2HC015KJ`) succeeded with exact MD5 and SHA1 hash verification, zero bad blocks, and confirmed integrity of `wendell_twumasi.txt` inside the acquired image[cite: 13, 14, 15, 16]. All `51` segments (`.E01`–`.E51`) and the summary log remain preserved together in `E:\FTK_Forensic_Image` for chain-of-custody and downstream forensic analysis[cite: 14, 16].

