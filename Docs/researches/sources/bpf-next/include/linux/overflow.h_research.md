# Research: sources/bpf-next/include/linux/overflow.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/overflow.h`
- Generic integer overflow-checking and size-calculation helper library.
- Important symbols/config: primitive checked ops (`check_add/sub/mul/shl_overflow`), wrapping ops, type-range checks (`overflows_type`, `castable_to_type`), range guards, and saturated `size_mul/add/sub`, `array_size`, `struct_size`, `DEFINE_FLEX`, etc.
- Dependencies/integration: leans heavily on compiler builtins, constant-expression selection, and type-introspection macros from core compiler headers. It underpins hardened allocation-size and bounds calculations across the kernel.
- Risks/study notes: many helpers deliberately preserve attempted results even on overflow, so callers must still check the boolean return. `DEFINE_FLEX`/`__counted_by` helpers are compile-time heavy and intended to make flexible-array sizing less error-prone, but misuse can still hide in implicit type conversions if callers bypass these wrappers.
