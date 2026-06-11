# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme3_ctrl_regs.h

Source group: `group-000992-94ae7341e77c`
Grouped report: `Docs/researches/groups/group-000992-94ae7341e77c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme3_ctrl_regs.h`
- This is the `MME3_CTRL` counterpart to `MME2_CTRL`: same auto-generated MME control surface, rebased to the `0x1E0000` region for a different engine instance.
- The symbol structure is effectively identical to MME2: live `ARCH_*` descriptor programming, `CMD/STATUS/RESET/INTR/PCU` control registers, and four `SHADOW_{0..3}_*` descriptor banks.
- Because the register names and ordering match MME2 closely, integration code can likely share descriptor-construction logic across MME instances and vary only the base register set chosen at compile time or runtime.
- This header therefore defines a second hardware ABI endpoint for the same operation model: tensor geometry, AGU offsets, sync/perf metadata, padding, and rate-limiter state all map one-for-one with the MME2 control file.
- Risks and study notes: the near-isomorphism with `mme2_ctrl_regs.h` is useful for reuse but dangerous for wrong-instance access; review code for accidental cross-engine constant use, especially around shadow-bank offsets and split high/low address registers.
