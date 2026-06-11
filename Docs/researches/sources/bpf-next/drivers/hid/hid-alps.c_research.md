# Research: sources/bpf-next/drivers/hid/hid-alps.c

Source group: `group-001856-6145804197f6`
Grouped report: `Docs/researches/groups/group-001856-6145804197f6_research.md`

## `sources/bpf-next/drivers/hid/hid-alps.c`
Custom HID driver for ALPS touchpads/dual-point devices, covering at least U1 and T4 families. It bypasses normal HID input mapping and builds multitouch plus optional pointing-stick devices from raw reports and vendor register transactions.

Important symbols/configuration:
- Product-family constants distinguish U1 vs T4 protocol variants.
- `struct alps_dev` is the central device state: primary input, optional secondary stick input, geometry, button counts, device type, and capabilities.
- Register access helpers:
  - `u1_read_write_register()` uses `U1_FEATURE_REPORT_ID`, checksum-by-sum, and feature report set/get.
  - `t4_read_write_register()` uses `T4_FEATURE_REPORT_ID`, Fletcher-like checksum via `t4_calc_check_sum()`.
- Initialization:
  - `u1_init()` reads geometry/button registers, enables absolute touchpad mode, optionally enables stick-pointer absolute mode.
  - `T4_init()` derives sensor grid dimensions and enables advanced absolute feed.
- Event parsing:
  - `u1_raw_event()` decodes touch contacts and optional stick reports.
  - `t4_raw_event()` decodes 5-contact absolute reports.
  - `alps_raw_event()` dispatches by product family.
- `alps_input_mapping()` returns `-1` unconditionally, so generic HID mappings are suppressed and the driver owns input construction in `alps_input_configured()`.

Dependencies/integration:
- Deeply tied to Linux HID/input/MT APIs: `hid_hw_raw_request`, `input_mt_*`, `input_set_abs_params`, secondary `input_dev` allocation/registration.
- `alps_input_configured()` temporarily opens hardware and starts device I/O so it can query firmware registers before finalizing input capabilities.
- Power-management hooks `.resume` and `.reset_resume` replay the protocol-mode setup through `alps_post_reset()`.

Risks/study notes:
- Raw parsers assume correct report sizes and layouts; `size` is mostly ignored once `data[0]` matches a report ID.
- T4 register response validation uses direct casts like `*(u32 *)&readbuf[6]`, which rely on layout/alignment assumptions and are less robust than the file’s own unaligned helpers.
- Secondary pointing-stick registration failure after primary setup returns an error late in configuration, so this path is worth checking when debugging partial bring-up.
- Because generic HID mapping is fully disabled, any missed report type or capability must be implemented here explicitly.
