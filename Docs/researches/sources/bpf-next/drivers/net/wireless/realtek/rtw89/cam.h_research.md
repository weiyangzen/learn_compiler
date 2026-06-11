# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/cam.h

Source group: `group-002889-6ab52ce2dbde`
Grouped report: `Docs/researches/groups/group-002889-6ab52ce2dbde_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/cam.h`
- Purpose: defines the packed H2C/DCTL command layouts and bit masks used by `cam.c` to program address CAM, BSSID CAM, and security-entry metadata.
- Important symbols/configuration: `struct rtw89_h2c_addr_cam_v0` and `struct rtw89_h2c_addr_cam` are the address/BSSID CAM payloads; `ADDR_CAM_W*` masks describe each field placement. `struct rtw89_h2c_dctlinfo_ud_v1/v2/v3` plus `DCTLINFO_V*_W*` masks model three generations of DCTL update descriptors, with v2/v3 adding larger valid-bitmaps and MLD address fields. Public prototypes expose init/deinit, serialization, and key add/del APIs.
- Dependencies: includes `core.h` for all driver-private structs used in prototypes. Uses kernel bitfield conventions (`GENMASK`, `BIT`) and packed little-endian word arrays, so consumers are expected to use `le32_encode_bits()`/`cpu_to_le32()` rather than direct assignment.
- Integration role: this header is the shared ABI contract between CAM state management code and firmware-command building code. Versioned descriptor structs here explain why `cam.c` has separate fillers for v1/v2/v3.
- Risks: field layouts vary materially across versions, especially MACID width and security-entry packing, so version mismatches between caller selection logic and firmware expectations would corrupt the command stream. The mask-only interface is compact but easy to misuse if a caller encodes a value with the wrong versioned macro.
- Study notes: compare v1/v2/v3 side by side before changing any CAM serialization; several field names are similar but occupy different bit ranges. `RTW89_SEC_CAM_LEN` and the `SEC_ENT` masks are the key constants that tie the software bookkeeping to firmware-visible table slots.
