# Research: sources/bpf-next/arch/s390/kernel/sthyi.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/sthyi.c`
- Emulates or forwards the STHYI instruction, exposing hypervisor/LPAR CPU capacity and identity data to the kernel and userspace syscall `s390_sthyi`.
- Data model is packed output sections `hdr_sctn`, `mac_sctn`, `par_sctn`; output is cached for 1 second in `sthyi_cache` under `sthyi_mutex` because backing hypervisor calls are expensive.
- Information sources are `stsi()`, `diag204()` extended CPU/partition data, and `diag224()` CPU-type/name mapping; `fill_diag()` derives shared/dedicated CP/IFL counts, caps, group caps, weights, and flags.
- `fill_dst()` prefers real STHYI when facility 74 exists; otherwise it synthesizes the page-sized result and preserves cached data on `-EBUSY`.
- Integration role: exported `sthyi_fill()` API plus `SYSCALL_DEFINE4(s390_sthyi)` userspace interface.
- Risks/study notes: packed wire-format structures are ABI-sensitive; validity bits are crucial because partial source failures are represented in-band; cache reuse on busy conditions means callers may receive stale but intentionally retained data.
