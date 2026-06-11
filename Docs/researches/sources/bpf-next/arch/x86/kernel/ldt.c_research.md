# Research: sources/bpf-next/arch/x86/kernel/ldt.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/ldt.c`
- Purpose: manages per-mm Local Descriptor Tables, including `modify_ldt` syscall handling, PTI alias mapping, fork duplication, install/switch, and teardown.
- Key symbols/config: `load_mm_ldt()`, `switch_ldt()`, `alloc_ldt_struct()`, PTI helpers `map_ldt_struct()`/`unmap_ldt_struct()`, `install_ldt()`, `ldt_dup_context()`, `destroy_context_ldt()`, `write_ldt()`, `read_ldt()`, and `SYSCALL_DEFINE3(modify_ldt, ...)`.
- Dependencies/integration: interacts with mm context locks/semaphores, CPU TLB state, paravirt LDT alloc/free hooks, PTI page-table management, Xen PV detection, and x86 segment load helpers.
- Risks/study notes: lock ordering is documented at top; PTI uses two alias slots so old and new LDTs can coexist during cross-CPU switch; 16-bit segments are rejected when unsupported or on Xen PV; LDT updates replace the whole immutable `ldt_struct` rather than mutating in place.
