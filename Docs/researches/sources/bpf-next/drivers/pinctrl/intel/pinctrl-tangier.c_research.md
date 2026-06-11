# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-tangier.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-tangier.c`
- Purpose: reusable Tangier pinctrl core implementing pinctrl, pinmux, pinconf, and probe logic around Tangier MMIO `BUFCFG` registers.
- Important symbols: `BUFCFG_*` bitfields, family helpers (`tng_get_family`, `tng_get_bufcfg`, `tng_update_bufcfg`), ops tables (`tng_pinctrl_ops`, `tng_pinmux_ops`, `tng_pinconf_ops`), and exported `devm_tng_pinctrl_probe`.
- Dependencies/integration: uses `struct tng_pinctrl`/`tng_family` from the header, Intel group/function descriptors, generic pinctrl core, and per-SoC `device_get_match_data()` payloads.
- Risks/study notes: group config getters assume all pins in a group share the first pin’s state; protected families fail with `-EBUSY`/`-ENOTSUPP`; repeated family lookup is linear; most register writes are serialized with `guard(raw_spinlock_irqsave)`.
