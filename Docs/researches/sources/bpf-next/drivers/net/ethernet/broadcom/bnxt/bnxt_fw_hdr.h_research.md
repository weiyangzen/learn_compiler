# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_fw_hdr.h

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_fw_hdr.h`
- Purpose: defines on-disk firmware/microcode header and trailer formats plus Broadcom-specific family/code/media enums used for validation before flashing.
- Important symbols/config: `BNXT_FIRMWARE_BIN_SIGNATURE`, `BNXT_UCODE_TRAILER_SIGNATURE`, `struct bnxt_fw_header`, `struct bnxt_ucode_trailer`, `enum SUPPORTED_FAMILY`, `enum SUPPORTED_CODE`, `enum SUPPORTED_MEDIA`.
- Dependencies: standalone layout header, consumed by firmware flashing logic in `bnxt_ethtool.c`.
- Integration role: gives the driver enough ABI detail to reject wrong-family, wrong-code-type, malformed, or bad-CRC images before NVM writes.
- Risks: these structures are firmware ABI; field size/order changes would break compatibility. Validation code assumes exact enum/code mappings, especially `DEVICE_CUMULUS_FAMILY` and `CODE_*` values.
- Study notes: pair with `bnxt_flash_firmware()` and `bnxt_flash_microcode()` to see how each field is enforced.
