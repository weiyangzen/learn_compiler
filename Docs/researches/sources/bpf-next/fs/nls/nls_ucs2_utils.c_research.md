# Research: sources/bpf-next/fs/nls/nls_ucs2_utils.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_ucs2_utils.c`
Defines the shared UCS-2 uppercase conversion tables exported to other kernel code. The major symbols are `NlsUniUpperTable`, several compressed range delta arrays (`UniCaseRangeU03a0`, `U0430`, `U0490`, `U1e00`, `Uff40`), and the exported `NlsUniUpperRange[]`. Integration role is data-provider for inline helpers in `nls_ucs2_utils.h`, with GPL-only symbol exports. Risks/study notes: table correctness is critical because helpers do unchecked index arithmetic; ranges are compressed and not self-describing, so edits are high-risk without regeneration tooling.
