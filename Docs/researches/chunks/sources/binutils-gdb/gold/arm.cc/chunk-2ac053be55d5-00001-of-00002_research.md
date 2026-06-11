## `sources/binutils-gdb/gold/arm.cc`

Purpose: ARM backend implementation for the `gold` linker. This chunk covers core ARM target machinery for stub generation/relaxation, `.ARM.exidx` unwind-section fixing, ARM/Thumb relocation encoding helpers, GOT/PLT setup, and ARM-specific object-file metadata handling.

Important symbols and configuration:
- `Arm_reloc_property_table* arm_reloc_property_table`: global relocation-property cache, initialized only when ARM becomes the selected target.
- Branch-range constants like `ARM_MAX_*`, `THM_MAX_*`, `THM2_MAX_*`: drive veneer/stub decisions for out-of-range ARM/Thumb branches.
- `Insn_template`, `Stub_template`, `Stub`, `Reloc_stub`, `Cortex_a8_stub`, `Arm_v4bx_stub`, `Stub_factory`: model linker-generated veneers/stubs, their instruction layouts, reloc slots, and per-type construction.
- `Stub_type` enum and `DEF_STUBS`: enumerate all supported veneer kinds, including PIC/non-PIC, ARM/Thumb interworking, Cortex-A8 erratum veneers, and ARMv4 `BX` fixups.
- `Stub_table<big_endian>`: owns all stubs attached to a relaxed input section; handles layout, writing, relocation, and final offset assignment.
- `Arm_input_section<big_endian>` / `Arm_output_section<big_endian>`: ARM-specific relaxed-section wrappers used to attach stub tables and to regroup input sections for relaxation.
- `Arm_exidx_*` classes:
  - `Arm_exidx_input_section`: metadata for `.ARM.exidx` inputs.
  - `Arm_exidx_fixup`: merges duplicate unwind entries and inserts synthetic `EXIDX_CANTUNWIND` coverage entries.
  - `Arm_exidx_merged_section`: materializes compacted exidx output after merge.
  - `Arm_exidx_cantunwind`: emits synthetic 8-byte sentinel entries.
- `Arm_relobj<big_endian>` / `Arm_dynobj<big_endian>`: ARM-specialized ELF object readers tracking stub tables, mapping symbols, `.ARM.attributes`, processor flags, Cortex-A8 workarounds, and exidx linkage.
- `Target_arm<big_endian>`: central ARM target class. Visible responsibilities include stub scanning/relocation, TLS/GOT/PLT creation, ARM EABI attribute merging, `R_ARM_TARGET1/2` policy, Cortex-A8 handling, and relocatable-link special cases.
- `Arm_relocate_functions<big_endian>`: low-level relocation encoders/decoders for many ARM and Thumb relocation formats, including MOVW/MOVT, branch immediates, PREL31, TLS/GOT, grouped relocations, and `R_ARM_V4BX`.
- `parameters->options()` gates behavior in many places: `relocatable`, `be8`, `pic_veneer`, `long_plt`, `now`, `fix_v4bx`, `fix_arm1176`, `merge_exidx_entries`, `target1-*`, `target2`, and Cortex-A8-related options.

Dependencies:
- Heavy coupling to gold internals: `object.h`, `symtab.h`, `layout.h`, `output.h`, `target.h`, `reloc.h`, `target-reloc.h`, `gc.h`, `copy-relocs.h`, `tls.h`, `attributes.h`.
- Uses `elfcpp` for ELF constants, typed readers/writers, endian-aware swaps, and ABI enums like `SHT_ARM_EXIDX`, `EXIDX_CANTUNWIND`, relocation codes, and CPU attribute tags.
- Depends on ARM ABI conventions:
  - mapping symbols `$a/$t/$d`
  - `.ARM.attributes`
  - `.ARM.exidx`/PREL31 unwind encoding
  - Thumb interworking and BE8 instruction byte order.

Integration role:
- This file is the ARM target backend that plugs into gold’s generic target/object/layout pipeline.
- During symbol reading it collects ARM-specific metadata and discovers broken/missing `.ARM.exidx` links.
- During relaxation it groups text sections, inserts stub tables, chooses veneer types, and later relocates/writes those stubs.
- During relocation it applies ARM/Thumb instruction rewrites directly, including branch rewriting, TLS/GOT fixups, and ARMv4 interworking veneers.
- During output construction it owns ARM GOT/PLT conventions and dynamic relocation section ordering, including `R_ARM_IRELATIVE`.
- During GC/ICF-sensitive processing it preserves implicit `.ARM.exidx` reachability and adjusts local symbol counts after unwind-entry merging.

Risks and tricky areas:
- Endianness and BE8 handling are easy to get wrong; the code mixes logical instruction encoding with byte-swapped output paths, including a post-relocation BE8 pass based on mapping symbols.
- Stub correctness depends on precise branch-range math, ARM/Thumb mode bits, and architecture feature detection (`v4T`, `v5T`, Thumb-2, Thumb-only).
- `.ARM.exidx` fixup mutates section structure and symbol survivorship; mistakes can break unwinding or local symbol tables.
- `Reloc_stub::Key::name()` appears buggy in the global-symbol branch: it deletes `buffer` before constructing `std::string(buffer)`, which would read freed memory.
- Cortex-A8 workaround logic is highly stateful: it records candidate relocs, marks sections, synthesizes veneers, then patches final output ranges later.
- Performance-sensitive global state (`arm_reloc_property_table`) avoids per-call initialization/locking, but increases implicit target-wide coupling.
- Several paths explicitly tolerate malformed producer output rather than rejecting it, so behavior around broken inputs is compatibility-driven and subtle.

Study notes:
- Read this file in layers: `Insn_template`/`Stub_template` -> `Stub_table` -> `Target_arm` scan/relax hooks -> `Arm_relocate_functions`.
- The mapping-symbol flow is important: local-symbol scan records `$a/$t/$d`, later used for Cortex-A8 scanning and BE8 swapping.
- The `.ARM.exidx` path is a separate subsystem from branch veneers; follow `do_read_symbols` -> `make_exidx_input_section` -> `fix_exidx_coverage` -> `update_output_local_symbol_count`.
- `Stub_addend_reader<SHT_REL>` is a good anchor for understanding how branch addends are decoded from instruction bits before stub decisions.
- This chunk ends mid-PLT implementation; PLT entry encoding details are only partially visible here.
