# Research: sources/binutils-gdb/gdb/gdbarch-gen.c

Source group: `group-000309-7b09069deba9`
Grouped report: `Docs/researches/groups/group-000309-7b09069deba9_research.md`

## `sources/binutils-gdb/gdb/gdbarch-gen.c`
- Purpose: generated implementation of GDB’s dynamic architecture object. It defines `struct gdbarch`, allocates/populates it from `gdbarch_info`, validates required architecture hooks in `verify_gdbarch`, dumps current settings in `gdbarch_dump`, and exposes the large getter/setter/call-wrapper API used by the rest of GDB.

- Important symbols/configuration:
  - `struct gdbarch`: central per-architecture state bag. It mixes scalar ABI facts (`byte_order`, `ptr_bit`, `num_regs`, `osabi`) with a very large set of function-pointer hooks for register access, frame unwinding, breakpoints, displaced stepping, solib/corefile handling, tracing, syscall info, memtagging, auxv parsing, and shadow stack support.
  - Defaults are embedded directly in member initializers, e.g. `default_unwind_pc`, `default_print_insn`, `unsigned_pointer_to_address`, `generic_skip_trampoline_code`. Optional hooks default to `nullptr`; required ones are checked later.
  - `gdbarch_alloc(...)`: constructs a fresh `gdbarch`, moves in `tdep`, and seeds foundational fields from `gdbarch_info`.
  - `verify_gdbarch(...)`: enforces required fields such as `bfd_arch_info`, `num_regs`, `register_name`, `register_type`, `skip_prologue`, `inner_than`, `breakpoint_kind_from_pc`, plus consistency rules like `return_value` vs `return_value_as_value`, displaced-step hook pairings, and minimum displaced-step buffer length. It also derives defaults for `addr_bit`, `dwarf2_addr_size`, and `displaced_step_buffer_length`.
  - `gdbarch_dump(...)`: exhaustive diagnostics printer for all fields and hook-presence predicates; this is the main introspection aid when debugging architecture bring-up.
  - Accessor pattern: each hook typically gets `gdbarch_X_p` predicate, `gdbarch_X` checked dispatcher, and `set_gdbarch_X` setter. Non-optional scalar getters often assert that initialization changed sentinel values.

- Dependencies visible here:
  - Heavy dependence on GDB core types and subsystems: `regcache`, `readable_regcache`, `frame_info_ptr`, `value`, `type`, `objfile`, `symbol`, `thread_info`, `inferior`, `program_space`, `ui_file`, `ui_out`, `target_ops`, `bfd`, `asection`, `bfd_section`.
  - Architecture metadata comes from BFD and target description layers: `bfd_arch_info`, `bfd_endian`, `target_desc`, `gdb_osabi`.
  - Many behaviors are delegated to defaults or helpers defined elsewhere: `default_*`, `generic_*`, `legacy_*`, `make_target_solib_ops`, `no_op_reg_to_regnum`.
  - Generated status matters: header comment says regenerate via `./gdbarch.py`.

- Integration role:
  - This file is effectively GDB’s architecture/ABI dispatch table implementation. Target-specific code installs hook implementations via `set_gdbarch_*`; generic debugger logic calls the normalized `gdbarch_*` wrappers without knowing the active ISA/ABI.
  - It also centralizes invariants around optional vs required hooks, which is important for multi-arch support and for avoiding per-callsite null checks across the debugger.

- Risks:
  - Generated file risk: manual edits are brittle and will be overwritten; real source of truth is the generator/spec.
  - Large surface area: adding or changing one hook affects validation, dump output, predicates, and callers. Incomplete target initialization will fail late via `verify_gdbarch` or asserts in wrappers.
  - Sentinel/default coupling is subtle: some fields are “valid if nonzero/non-null”, others always valid because a default function is preinstalled. Misunderstanding which category a hook belongs to can create target bring-up bugs.
  - Optional hook contract is strict: callers must use `_p` predicates before some getters or dispatchers; many wrappers assert rather than recover.
  - `gdbarch_dump` and `gdbarch_debug >= 2` logging are useful diagnostically but can be noisy and expensive.

- Study notes:
  - Read this as infrastructure, not target logic. The interesting target behavior lives in the hook implementations installed elsewhere.
  - A practical way to study it is by subsystem clusters: register/model hooks, call/return ABI hooks, breakpoint/single-step hooks, corefile/solib hooks, trace/syscall hooks, and newer security/runtime hooks like memtags and shadow stacks.
  - The validation rules in `verify_gdbarch` are the quickest guide to what a new architecture port must provide versus what it can inherit from generic defaults.
