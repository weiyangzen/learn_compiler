# Research: sources/bpf-next/lib/codetag.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/codetag.c`
- Purpose: infrastructure for discovering, registering, iterating, and unloading linker-emitted code tag sections across built-in code and modules.
- Important symbols: `codetag_register_type()`, iterator helpers (`codetag_get_ct_iter`, `codetag_next_ct`), text formatter `codetag_to_text()`, module hooks (`codetag_load_module`, `codetag_unload_module`, section alloc/free helpers).
- Dependencies/config: uses `idr`, `kallsyms`, module lifecycle hooks, RW semaphores, and a type descriptor `codetag_type_desc` with callbacks for load/unload/section-memory policy.
- Integration role: generic backbone for subsystems that annotate code locations into dedicated sections and later need runtime enumeration or module-aware accounting.
- Risks: iteration correctness depends on `mod_seq` tracking across module churn; kallsyms-based section start/stop lookup must match linker-emitted symbol naming; unloading waits for `kvfree_rcu_barrier()`.
- Study notes: each codetag type has its own module registry and callbacks; built-ins are treated as a pseudo-module via `codetag_module_init(cttype, NULL)`.
