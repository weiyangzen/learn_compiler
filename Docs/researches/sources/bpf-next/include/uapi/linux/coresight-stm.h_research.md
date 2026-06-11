# Research: sources/bpf-next/include/uapi/linux/coresight-stm.h

Source group: `group-003868-bd42dbf1e28e`
Grouped report: `Docs/researches/groups/group-003868-bd42dbf1e28e_research.md`

## `sources/bpf-next/include/uapi/linux/coresight-stm.h`
Purpose: minimal UAPI for CoreSight STM trace transaction flags and option modes. Important symbols: `STM_FLAG_TIMESTAMPED`, `STM_FLAG_MARKED`, `STM_FLAG_GUARANTEED`, and option enum values `STM_OPTION_GUARANTEED` / `STM_OPTION_INVARIANT`. Dependencies/integration: includes `linux/const.h` for `_BITUL`; intended for userspace trace emitters configuring STM packets. Risks/study notes: semantics are timing-sensitive rather than merely decorative, so the guaranteed/invariant distinction matters for performance and trace loss behavior.
