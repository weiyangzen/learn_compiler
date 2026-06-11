# Research: sources/bpf-next/drivers/media/i2c/adv748x/adv748x.h

Source group: `group-002129-fccdfc6b5355`
Grouped report: `Docs/researches/groups/group-002129-fccdfc6b5355_research.md`

## `sources/bpf-next/drivers/media/i2c/adv748x/adv748x.h`
- Purpose: shared internal header defining ADV748X page IDs, DT port numbering, pad enums, per-block state structs, register helpers/macros, and function prototypes used across the multi-file driver.
- Important symbols/configuration: `struct adv748x_state` owns all page clients/regmaps plus embedded `hdmi`, `afe`, `txa`, and `txb` sub-states; helper macros like `io_read`, `sdp_write`, `cp_clrset`, `tx_write`, `is_txa`, `is_afe_enabled`, and `adv748x_get_remote_sd()` encode most cross-file coupling.
- Dependencies/integration: included by every ADV748X compilation unit; effectively the ABI between core, HDMI, AFE, and CSI-2 source files.
- Risks/study notes: many helpers are read-modify-write macros that perform multiple register accesses inline, so locking discipline is external; the header mixes state layout, hardware map, and convenience APIs, making it the best starting point for understanding the whole driver’s internal architecture.
