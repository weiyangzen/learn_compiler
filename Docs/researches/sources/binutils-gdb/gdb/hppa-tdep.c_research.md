# Research: sources/binutils-gdb/gdb/hppa-tdep.c

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-tdep.c`
- Purpose: main HPPA architecture backend; implements instruction decoding helpers, unwind-table ingestion/search, prologue skipping, stack unwinding, stub/trampoline handling, inferior calls, return conventions, register naming/types, PC semantics, breakpoint encoding, and core `gdbarch` setup for 32-bit and 64-bit PA-RISC.
- Important symbols: `hppa_objfile_private`/`hppa_unwind_info` attach per-objfile unwind metadata; `read_unwind_info` and `find_unwind_entry` internalize `$UNWIND_START$`, `.PARISC.unwind`, and `$UNWIND_END$`; `skip_prologue_hard_way`, `hppa_frame_cache`, and fallback/stub unwinders drive frame recovery; `hppa32_push_dummy_call`/`hppa64_push_dummy_call` and `hppa32_return_value`/`hppa64_return_value` encode ABI call/return rules.
- ABI/configuration: distinguishes 32-bit vs 64-bit through target descriptions or BFD address size; uses upward-growing stacks (`core_addr_greaterthan`); low two PC bits are privilege bits and are masked in pseudo PC reads/unwind; breakpoint is fixed `0x00010004`.
- Dependencies/integration: tightly coupled to BFD sections, ELF/SOM unwind metadata, objfile registries, frame-unwind/base, target descriptions, remote `g` packet guesses, symbol lookup, solib/trampoline hooks, and optional OSABI overlays via `gdbarch_init_osabi`.
- Risks: much logic is heuristic or format-specific, especially prologue scanning and stub detection; unwind accuracy depends on external unwind tables that may be missing, partial, or misleading; some code compensates for compiler scheduling and historically inconsistent metadata, which is fragile by nature.
- Study notes: key mental model is “prefer unwind tables, then targeted prologue reading, then fallback”; 64-bit HPPA uses function descriptors (`.opd`) and special function-pointer conversion; maintenance command `unwind` plus `set debug hppa` exist for diagnosing unwinding behavior.
