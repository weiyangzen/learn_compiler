# Research: sources/bpf-next/include/linux/mpls.h

Source group: `group-003788-99ed5c8cc96b`
Grouped report: `Docs/researches/groups/group-003788-99ed5c8cc96b_research.md`

## `sources/bpf-next/include/linux/mpls.h`
- Small MPLS helper header deriving host-usable masks from UAPI label-stack-field definitions.
- Important symbols: `MPLS_TTL_MASK`, `MPLS_BOS_MASK`, `MPLS_TC_MASK`, `MPLS_LABEL_MASK`.
- Integration role: kernel MPLS code can manipulate the logical field values without repeating shifts from `uapi/linux/mpls.h`.
- Risks/study notes: purely macro-level; correctness depends on the paired UAPI shift/mask definitions.
