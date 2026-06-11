# Research: sources/bpf-next/tools/lib/bpf/usdt.c

Source group: `group-004428-638999740912`
Grouped report: `Docs/researches/groups/group-004428-638999740912_research.md`

## `sources/bpf-next/tools/lib/bpf/usdt.c`
- Purpose: user-space half of libbpf USDT support; discovers USDT ELF notes, parses argument specs, allocates spec IDs, populates BPF maps, and attaches uprobes or uprobe-multi links.
- Important symbols: `struct usdt_manager`, `usdt_manager_new/free`, `usdt_manager_attach_usdt()`, `collect_usdt_targets()`, `parse_usdt_note()`, `parse_usdt_spec()`, architecture-specific `parse_usdt_arg()`.
- Dependencies: libelf/gelf for note and segment parsing, procfs `/proc/<pid>/maps` for shared-library address resolution, libbpf link/map/program APIs, feature detection (`kernel_supports`), and architecture-specific register layouts.
- Integration role: pairs with `usdt.bpf.h`; user-space materializes `struct usdt_spec` and either uses BPF cookies or maintains `ip->spec_id` map so BPF-side helpers can decode arguments at runtime.
- Risks/study notes: many invariants must stay exactly synchronized with `usdt.bpf.h` enum/struct definitions; shared-library attach without PID requires BPF cookie support; attachment deduplicates spec strings only within one logical attach; unsupported semaphore refcounting or unsupported arch syntax yields hard failures.
