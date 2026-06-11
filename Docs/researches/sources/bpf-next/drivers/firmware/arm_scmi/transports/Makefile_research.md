# Research: sources/bpf-next/drivers/firmware/arm_scmi/transports/Makefile

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/transports/Makefile`
- Purpose: object composition and build ordering for SCMI transport modules.
- Important symbols/config: module object groups for `scmi_transport_{smc,mailbox,optee,virtio}`; special `CFLAGS_REMOVE_smc.o += $(CC_FLAGS_FTRACE)` when `THUMB2_KERNEL && CC_IS_CLANG`.
- Dependencies/integration/risk/study notes: the SMC entry is intentionally listed before mailbox to preserve DT compatible matching precedence. The Thumb2/Clang rule avoids SMCCC register conflict with frame-pointer/ftrace use, which is ABI/toolchain-relevant rather than purely stylistic.
