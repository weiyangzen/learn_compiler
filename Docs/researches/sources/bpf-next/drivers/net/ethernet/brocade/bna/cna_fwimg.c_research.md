# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/cna_fwimg.c

Source group: `group-002421-b4a61ee73c9e`
Grouped report: `Docs/researches/groups/group-002421-b4a61ee73c9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/cna_fwimg.c`
- Purpose: firmware image loader/cache for CNA adapters, with per-ASIC image selection and host-endian conversion.
- Important symbols/configuration:
  - Global firmware cache: `bfi_fw`, `bfi_image_ct_cna`, `bfi_image_ct2_cna`, and their sizes.
  - `cna_read_firmware()` requests a firmware blob, caches its data pointer, records word count, and converts each `u32` from little-endian to host order in place.
  - `cna_get_firmware_buf()` selects CT vs CT2 firmware based on PCI device/ASIC helpers.
  - `bfa_cb_image_get_chunk()` and `bfa_cb_image_get_size()` expose firmware to other BFA/BNA layers.
- Dependencies:
  - Linux firmware loader, PCI device handle, `bfi.h` ASIC enums, and ASIC identification helpers (`BFA_PCI_DEVICE_ID_CT2`, `bfa_asic_id_ct()`).
- Integration role:
  - Used during probe before core initialization; supplies the firmware image backing later IOC/BFA initialization.
  - Exports a cached global image rather than per-device copies.
- Risks:
  - The code mutates the firmware buffer returned by the firmware loader during endian conversion; that assumes the buffer is writable and shared-use is safe.
  - Firmware state is global, so mixed-device lifetimes share one cached image per ASIC type.
  - `bfi_fw` is also global and released at module exit, so ownership is module-wide rather than device-scoped.
- Study notes:
  - This is small but ABI-relevant: it defines the exact endian assumption for on-disk firmware.
  - Cross-check with module metadata in `bnad.c` and firmware names in `cna.h` when tracing firmware bring-up.
