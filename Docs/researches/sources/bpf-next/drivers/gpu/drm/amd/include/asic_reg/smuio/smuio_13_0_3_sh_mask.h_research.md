# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_3_sh_mask.h

Source group: `group-001550-5f3c3048165c`
Grouped report: `Docs/researches/groups/group-001550-5f3c3048165c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_13_0_3_sh_mask.h`

This is the field-definition companion to the `13.0.3` offset header. It covers the same visible SMUIO subsets: reset, TSC/PWROK, software timer/interrupt control, MCM/misc discovery, scratch registers, and GPIO/SMIO state. It omits the broader I2C/ROM content seen in `13.0.2`, matching the narrower offset file.

Important symbols include `PWR_VIRT_RESET_REQ__VF_FLR/PF_FLR`, `PWR_IH_CONTROL__PWR_IH_CLK_GATE_EN`, the revised `SMUIO_MCM_CONFIG__*` layout, and the GPIO interrupt/pinstrap macros. `SMUIO_MCM_CONFIG` is a notable compatibility point: field placement differs from `13.0.2` and adds `CONSOLE_K`/`CONSOLE_A`, so code that decodes package metadata must be version-specific. `PWR_IH_CONTROL` also gains a bit 31 clock-gating field in this version.

Dependencies/integration are straightforward: driver code combines these masks with the `reg*` offsets from `smuio_13_0_3_offset.h` to manipulate MMIO registers safely. Risks are layout drift and naming similarity: several fields have the same semantic name across versions but changed shifts/masks, which can produce plausible-but-wrong values instead of obvious failures. Study notes: for `13.0.3`, the most informative deltas versus `13.0.2` are the MCM config repack, the addition of `PWR_VIRT_RESET_REQ`, and the tighter visible register set.
