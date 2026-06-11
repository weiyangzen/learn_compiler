# Research: sources/bpf-next/drivers/media/tuners/mt2060_priv.h

Source group: `group-002239-a77921359a54`
Grouped report: `Docs/researches/groups/group-002239-a77921359a54_research.md`

## `sources/bpf-next/drivers/media/tuners/mt2060_priv.h`
- Purpose: private register map, constants, and device state for `MT2060`.
- Important symbols/config: register offsets such as `REG_PART_REV`, `REG_LO_STATUS`, `REG_MISC_CTRL`, `REG_VGAG`; `PART_REV` is hardcoded to `0x63`. `struct mt2060_priv` stores config pointers, I2C handle, cached frequency, IF1, FM calibration result, write-size limit, and a `sleep` policy flag.
- Documentation value: the large register-table comment is effectively the driver’s datasheet summary, explaining bitfields and inferred meanings.
- Dependencies/integration: included only by the C implementation; exposes the optional `MT2060_SPURCHECK` compile-time hook.
- Risks: comments explicitly admit many bit meanings are uncertain. Sleep support is intentionally disabled by default for legacy attach users due to regression risk.
- Study notes: the register commentary is essential for understanding how `mt2060_set_params()` maps computed LO values into hardware registers.
