# Research: sources/bpf-next/drivers/usb/storage/sddr09.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/sddr09.c`
- Purpose: SmartMedia driver for SanDisk SDDR-09 / Shuttle EUSB-01 devices, including media geometry discovery, NAND ECC handling, logical-to-physical block mapping, and vendor command translation.
- Important symbols/config: large NAND support layer (`nand_flash_ids`, ECC tables, `nand_compute_ecc()`); `sddr09_card_info` stores capacity, page/block geometry, and LBA↔PBA maps; vendor commands are wrapped by `sddr09_read20/21/22`, `sddr09_writeX`, `sddr09_erase`, `sddr09_read_status`, and `sddr09_read_deviceID`; `sddr09_transport()` fakes inquiry/mode-sense/sense and translates `READ/WRITE_10`.
- Dependencies/integration: initialization path `sddr09_common_init()` resets configuration, allocates card info, and initializes ECC tables; probe supports both plain SDDR-09 and `USB_PR_DPCM_USB` combo-reader mode via `dpcm_transport()`.
- Risks/study notes: many media-format assumptions are embedded directly in mapping/ECC logic; fake-sense state (`sensekey`, `sensecode`, `havefakesense`) and ECC tables are file-scope statics, not per-device; write path rewrites whole physical blocks and repairs ECC opportunistically, so it is correctness-critical and hard to audit.
