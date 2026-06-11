# Research: sources/binutils-gdb/gdb/gnu-v3-abi.c

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/gnu-v3-abi.c`
- Purpose: implements GDB’s C++ ABI adapter for the GNU G++ v3 ABI and registers it via `cp_abi_ops`. It covers vtable layout synthesis, RTTI discovery, virtual dispatch, pointer-to-member decoding, vtable printing, trampoline skipping, and ABI-driven pass-by-reference inference.
- Important symbols: `gnu_v3_abi_ops`; per-arch caches `vtable_type_gdbarch_data` and `std_type_info_gdbarch_data`; synthesized vtable helpers `get_gdb_vtable_type`, `vtable_ptrdiff_type`, `vtable_address_point_offset`; object inspection paths `gnuv3_dynamic_class`, `gnuv3_get_vtable`, `gnuv3_rtti_type`, `gnuv3_get_typeid`; method-pointer logic `gnuv3_decode_method_ptr`, `gnuv3_print_method_ptr`, `gnuv3_method_ptr_to_value`; printing helpers `compute_vtable_size`, `gnuv3_print_vtable`; ABI return/call semantics in `gnuv3_pass_by_reference`.
- Dependencies: deep coupling to GDB type/value machinery (`type`, `value`, `builtin_type`, `lookup_*`, `value_*`), symbol lookup (`lookup_minimal_symbol*`, `cp_lookup_rtti_type`), DWARF property evaluation (`dwarf2_evaluate_property`), demangling, architecture hooks (`gdbarch_*`), and C++ metadata macros (`TYPE_FN_FIELD_*`, `TYPE_CPLUS_*`).
- Integration role: this is the concrete implementation behind C++-aware debugging behaviors for GNU v3 mangling/ABI. `INIT_GDB_FILE (gnu_v3_abi)` registers it and sets it as the auto default ABI.
- Risks: several operations intentionally guess or reconstruct ABI details from partial data, e.g. synthetic `ptrdiff_t`, no alignment modeling in synthesized vtable structs, RTTI/typeinfo lookup via minimal-symbol demangled names, and constructor triviality inference from incomplete DWARF producer support. Virtual base offset handling hard-fails on “old compiler” layouts or misalignment.
- Study notes: the file is organized around ABI services exposed through `cp_abi_ops`. The most important execution paths are `gnuv3_get_vtable` for object layout access, `gnuv3_decode_method_ptr` for member-function pointers, and `gnuv3_pass_by_reference` for ABI classification of class arguments/results.
