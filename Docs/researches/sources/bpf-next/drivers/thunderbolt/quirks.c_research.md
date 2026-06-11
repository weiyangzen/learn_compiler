# Research: sources/bpf-next/drivers/thunderbolt/quirks.c

Source group: `group-003369-61f6cca99af7`
Grouped report: `Docs/researches/groups/group-003369-61f6cca99af7_research.md`

## `sources/bpf-next/drivers/thunderbolt/quirks.c`
- Purpose: applies model/vendor-specific switch/router quirks after identification.
- Important symbols/config:
  - Hook implementations:
    - `quirk_force_power_link()`
    - `quirk_dp_credit_allocation()`
    - `quirk_clx_disable()`
    - `quirk_usb3_maximum_bandwidth()`
    - `quirk_block_rpm_in_redrive()`
  - `struct tb_quirk` matches on hardware vendor/device IDs and/or DROM vendor/device IDs.
  - `tb_quirks[]` covers Dell WD19TB, Intel Titan/Goshen/Barlow Ridge, Intel ADL/RPL/MTL hosts, and AMD Yellow Carp/Pink Sardine.
  - `tb_check_quirks()` walks the table and executes all matching hooks.
- Dependencies: switch identification fields (`config.vendor_id`, `config.device_id`, parsed `vendor`/`device`), constants from `tb.h` and `nhi.h`.
- Integration role: late policy patch-up layer to compensate for known firmware/hardware bugs affecting CLx, DP credits, USB3 bandwidth, force-power, and runtime PM.
- Risks:
  - Matching is additive; multiple quirks can apply to the same switch.
  - Some quirks depend on NVM version already being populated (`quirk_clx_disable`), so call ordering relative to DROM/NVM parsing matters.
- Study notes: short but important for behavior deltas; this file explains several non-obvious runtime policy deviations from nominal hardware behavior.
