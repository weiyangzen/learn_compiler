## `sources/binutils-gdb/gold/arm.cc`

This chunk is the core of gold’s 32-bit ARM backend after basic type/setup code: it emits ARM PLT/GOT content, scans relocations to decide what linker structures are needed, applies relocations, merges ARM EABI attributes, generates branch stubs, and performs ARM-specific finalization such as `.ARM.exidx` handling and Cortex-A8 erratum workarounds.

- Purpose:
  - `Output_data_plt_arm_*` writes ARM PLT entries, including short 12-byte and long 16-byte variants and corresponding GOT initialization.
  - `Target_arm<big_endian>::Scan` classifies ARM relocations, decides when to allocate GOT/PLT/TLS entries, and emits dynamic relocations for PIC/shared links.
  - `Target_arm<big_endian>::Relocate` performs static relocation fixups and dispatches TLS relocation handling.
  - Later code handles ARM-only link-time policies: section finalization, ELF header adjustment, EABI attribute merging, branch stub generation, `.ARM.exidx` coverage repair, and Cortex-A8 workaround insertion.

- Important symbols and configuration:
  - `Output_data_plt_arm_short` / `Output_data_plt_arm_long`: encode ARM PLT instruction templates directly; short PLT rejects offsets above `0x0fffffff` and suggests `--long-plt`.
  - `Target_arm::make_plt_entry`, `make_local_ifunc_plt_entry`, `make_plt_section`: lazy PLT/GOT section creation and symbol registration.
  - `got_mod_index_entry`, `relocate_tls`, `optimize_tls_reloc`: TLS relocation plumbing; optimization currently always returns `TLSOPT_NONE`.
  - `Scan::get_reference_flags`, `Scan::local`, `Scan::global`: the main relocation policy tables for local/global symbols.
  - `Relocate::should_apply_static_reloc`: crucial gate preventing double-application when a non-`R_ARM_RELATIVE` dynamic reloc preserves the addend in section data.
  - `get_real_reloc_type`: maps `R_ARM_TARGET1/2` through linker configuration.
  - `do_finalize_sections`, `merge_object_attributes`, `merge_processor_specific_flags`, `do_adjust_elf_header`: ARM ABI/state consolidation.
  - `do_relax`, `scan_reloc_for_stub`, `scan_span_for_cortex_a8_erratum`, `apply_cortex_a8_workaround`: relaxation/stub pipeline.

- Dependencies visible in the chunk:
  - Heavy use of generic gold infrastructure: `Layout`, `Symbol_table`, `Output_section`, `Output_segment`, `Input_objects`, `Reloc_section`, `Output_file`.
  - ELF/ABI constants and endian-aware reads/writes come from `elfcpp`.
  - ARM-specific metadata tables/functions such as `arm_reloc_property_table`, `Arm_relocate_functions`, `Attributes_section_data`, `Arm_relobj`, `Arm_output_section`, and stub classes drive most policy.
  - Global linker options are consulted through `parameters->options()` for PIC/shared/static mode, BE8, stub sizing, Cortex-A8 fixes, V4BX behavior, and warnings.

- Integration role:
  - This is the ARM target’s bridge between generic gold relocation walking and ARM ABI semantics.
  - The scan phase decides output sections and dynamic relocations; the relocate phase later materializes instruction/data fixups consistently with those earlier decisions.
  - Stub generation is tied into relaxation passes, so code layout changes can trigger more passes until stub sizes/placements stabilize.
  - Attribute merging and ELF-header rewriting ensure the produced binary advertises a coherent ARM EABI/CPU/profile/FP contract.

- Risks and sharp edges:
  - Large relocation switch statements duplicate logic between local/global scan and relocate paths; changes are easy to make inconsistently.
  - TLS optimization is explicitly unimplemented, so all supported TLS flows stay on conservative paths.
  - Relocatable-link support is partial: several relocation kinds are rejected because truncated addends cannot be preserved safely.
  - BE8 handling is selective and easy to mishandle because some writes use `Swap<32,false>` while others use target endianness.
  - IFUNC behavior is subtle: PLT use, `IRELATIVE`, and “function pointer equality” all interact.
  - Cortex-A8 workaround depends on relaxation layout and page-boundary conditions; it clears and rebuilds related stub state every pass.

- Study notes:
  - Read this chunk in three passes: `Scan::*` first, then `Relocate::*`, then the stub/relaxation code.
  - Track the invariant “scan decides whether dynamic reloc exists; relocate must respect that via `should_apply_static_reloc`”.
  - For ARM-specific behavior, the most informative tables are the relocation-type switches and the attribute merge switch in `merge_object_attributes`.
  - The `.ARM.exidx` and Cortex-A8 paths are specialized but important for correctness on real ARM binaries, not just optional optimizations.
