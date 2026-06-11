## `sources/binutils-gdb/bfd/elf64-ppc.h`
Purpose: PPC64 ELF backend interface shared between `ld` and BFD. This header is mostly a control/config surface for stub generation, TOC handling, TLS optimization, `.opd` editing, and multi-TOC partitioning.

Important symbols/configuration:
- `struct ppc64_elf_params` is the main contract. It carries linker-owned callbacks (`add_stub_section`, `layout_sections_again`, `edit`), the stub BFD, and many PPC64 policy flags.
- Notable knobs:
  - `group_size` controls stub section partitioning.
  - `tls_get_addr_opt`, `no_tls_get_addr_regsave` control special `__tls_get_addr` stub behavior.
  - `no_multi_toc`, `plt_static_chain`, `plt_thread_safe`, `plt_stub_align`, `plt_localentry0`, `power10_stubs`, `no_pcrel_opt` gate ABI/codegen details.
  - `non_overlapping_opd`, `emit_stub_syms`, `save_restore_funcs`, `object_in_toc` affect descriptor canonicalization, symbol emission, size optimizations, and TOC diagnostics.
- Exported entry points cover initialization and linker passes: stub BFD setup/building, `.opd`/`.toc` editing, TLS setup/optimization, TOC partition traversal, init/fini checks, and input-section iteration.

Dependencies/integration role:
- Uses core BFD/linker types (`bfd`, `asection`, `bfd_link_info`, `bfd_vma`).
- Intended as a backend-private API boundary: linker code populates `ppc64_elf_params`, then BFD backend code drives stub/TOC/TLS passes through these hooks.

Risks/study notes:
- Many fields are plain `int` feature toggles; backend behavior depends on correct initialization and consistent defaults.
- Callback-based control flow means call ordering matters, especially around section layout restarts and stub section creation.
- `.opd` and multi-TOC handling are ABI-sensitive; `non_overlapping_opd` and `no_multi_toc` likely affect link correctness, not just optimization.

## `sources/binutils-gdb/bfd/elf64-s390.c`
Purpose: Full 64-bit S/390 ELF backend for BFD/linking. This file defines relocation semantics, GOT/PLT/TLS/IFUNC handling, dynamic section sizing/finalization, unwind metadata for linker-generated PLT code, core-note parsing, and backend registration.

Important symbols/configuration:
- `elf_howto_table[]` is the central relocation definition table. It maps `R_390_*` relocations to BFD howtos, including custom handlers for TLS pseudo-relocs (`s390_tls_reloc`) and large-displacement encoding (`s390_elf_ldisp_reloc`).
- Reloc lookup/conversion path:
  - `elf_s390_reloc_type_lookup`
  - `elf_s390_reloc_name_lookup`
  - `elf_s390_info_to_howto`
- Linker state extensions:
  - `struct elf_s390_link_hash_entry` adds `gotplt_refcount`, `tls_type`, IFUNC resolver location tracking.
  - `struct elf_s390_obj_tdata` stores local PLT and local GOT TLS metadata.
  - `struct elf_s390_link_hash_table` caches dynamic sections, `.plt` unwind state, TLS LDM GOT state, and linker options (`struct s390_elf_params *params`).
- ABI/layout constants:
  - `ELF_DYNAMIC_INTERPRETER`, `PLT_FIRST_ENTRY_SIZE`, `PLT_ENTRY_SIZE`, `GOT_ENTRY_SIZE`, `RELA_ENTRY_SIZE`.
  - `elf_s390x_plt_entry` and `elf_s390x_first_plt_entry` are raw instruction templates for PLTn and PLT0.
- Unwind metadata for linker-created PLT:
  - `.eh_frame`: `elf_s390x_eh_frame_plt`
  - `.sframe`: `elf_s390x_sframe_plt`, `elf_s390x_sframe_plt_fre`, plus `_bfd_s390_elf_create_sframe_plt` / `_bfd_s390_elf_write_sframe_plt`
- Major linker passes:
  - `elf_s390_check_relocs`: scans relocs, allocates/refcounts GOT/PLT/TLS state, detects IFUNC/TLS/copy-reloc needs.
  - `elf_s390_adjust_dynamic_symbol`: decides PLT vs copy reloc vs direct resolution.
  - `allocate_dynrelocs`, `elf_s390_late_size_sections`: assign section sizes/offsets for GOT/PLT/relocs.
  - `elf_s390_relocate_section`: applies static relocations, emits dynamic relocs, performs TLS relaxations and some instruction rewriting.
  - `elf_s390_finish_dynamic_symbol`, `elf_s390_finish_dynamic_sections`: serialize PLT/GOT/rela contents and finalize dynamic tags.
- Extra target hooks:
  - core dump note parsing/writing (`elf_s390_grok_prstatus`, `elf_s390_grok_psinfo`, `elf_s390_write_core_note`)
  - optional `PT_S390_PGSTE` support via `elf_s390_additional_program_headers` / `elf_s390_modify_segment_map`
  - target registration macros near the end bind this file into `elf64-target.h`.

Dependencies/integration role:
- Depends on BFD ELF internals, S/390 ABI headers, DWARF unwind constants, and SFrame APIs.
- Includes `elf-s390-common.c` with `#define ELF64 1`, so some backend logic is shared with 32-bit support but specialized here for ELF64.
- Heavily integrated with generic ELF linker services: dynamic section creation, symbol hash traversal, GC hooks, section-relative relocation mapping, and runtime tag emission.

Risks/study notes:
- This file mixes policy, ABI encoding, and relocation application; it is central and fragile.
- TLS optimization is complex: `elf_s390_tls_transition`, `tls_type` state, emitted dynamic relocs, and instruction patching must stay aligned.
- IFUNC handling is pervasive: local IFUNC PLTs, explicit GOT slots, IPLT/IGOTPLT/IRELPLT sections, and pointer-equality semantics are all intertwined.
- Several code paths rewrite machine instructions in-place based on relocation context; correctness depends on exact opcode matching and offset assumptions.
- Dynamic reloc retention/elimination for copy-reloc avoidance (`ELIMINATE_COPY_RELOCS`) is subtle and affects executable/shared linking behavior.
- PLT unwind generation exists in both `.eh_frame` and `.sframe`; linker-generated metadata must stay consistent with emitted PLT instruction templates.

## `sources/binutils-gdb/bfd/elf64-sparc.c`
Purpose: 64-bit SPARC ELF backend with special handling for SPARC-specific relocation encoding, STT_REGISTER symbols, e_flags compatibility rules, dynamic relocation classification, and target variants (GNU, FreeBSD, Solaris).

Important symbols/configuration:
- Relocation table I/O is customized because `R_SPARC_OLO10` stores a secondary addend in `ELF64_R_TYPE_DATA`.
  - `elf64_sparc_slurp_one_reloc_table` expands one external `R_SPARC_OLO10` into two internal relocs: `R_SPARC_LO10` and `R_SPARC_13`.
  - `elf64_sparc_write_relocs` can merge the paired internal form back into `R_SPARC_OLO10`.
  - Upper-bound helpers (`elf64_sparc_get_reloc_upper_bound`, `elf64_sparc_get_dynamic_reloc_upper_bound`) double capacity estimates accordingly.
- Canonical relocation API:
  - `elf64_sparc_slurp_reloc_table`
  - `elf64_sparc_canonicalize_reloc`
  - `elf64_sparc_canonicalize_dynamic_reloc`
  - `elf64_sparc_finalize_section_relocs`
- STT_REGISTER symbol support:
  - `elf64_sparc_add_symbol_hook` validates/registers `%g2/%g3/%g6/%g7` application registers and rejects conflicts with normal symbols.
  - `elf64_sparc_output_arch_syms` re-emits these symbols during output.
  - `elf64_sparc_get_symbol_type`, `elf64_sparc_symbol_processing`, `elf64_sparc_print_symbol_all` preserve/display this unusual symbol class.
- ELF flag merging:
  - `elf64_sparc_merge_private_bfd_data` reconciles `e_flags`, especially ISA extensions (`EF_SPARC_SUN_US1`, `EF_SPARC_SUN_US3`, `EF_SPARC_HAL_R1`) and memory-model bits (`EF_SPARCV9_MM`).
  - Dynamic objects are treated specially: their architecture/memory-ordering flags are not allowed to drive the final output choice.
- Other target-specific hooks:
  - `elf64_sparc_fake_sections` forces `.stab` entry size to 12 even in 64-bit mode.
  - `elf64_sparc_reloc_type_class` classifies dynamic relocs, including IFUNC via dynsym inspection.
- Backend registration:
  - Uses many shared SPARC helpers from `elfxx-sparc.h`.
  - Builds multiple target vectors via repeated `elf64-target.h` inclusion:
    - generic GNU `elf64-sparc`
    - FreeBSD `elf64-sparc-freebsd`
    - optional Solaris `elf64-sparc-sol2`
  - Solaris variant overrides TLS alignment and special-section field copying hook.

Dependencies/integration role:
- Relies on shared SPARC ELF infrastructure (`elfxx-sparc.h`, opcode tables, Solaris helpers).
- This file is the ELF64 “adapter” that customizes generic SPARC logic where ABI details differ, especially relocation encoding and STT_REGISTER handling.

Risks/study notes:
- The dual internal/external representation of `R_SPARC_OLO10` is the key complexity; buffer sizing, canonical counts, and writeback logic all depend on it.
- STT_REGISTER support is architecture-specific and intentionally bypasses normal symbol-hash handling in places; it is easy to break symbol-type consistency checks.
- `e_flags` merge rules encode ABI policy, not just metadata copying; mixing HAL- and UltraSPARC-specific inputs is explicitly rejected.
- Multiple target variants are generated by macro reconfiguration and repeated inclusion of `elf64-target.h`; this pattern is compact but easy to misread during maintenance.

## `sources/binutils-gdb/bfd/elf64-tilegx.c`
Purpose: Thin ELF64 TILE-Gx backend wrapper. Most target logic is delegated to shared TILE-Gx helpers; this file mainly supplies Linux core-note parsing and binds ELF backend hooks/macros for big- and little-endian target vectors.

Important symbols/configuration:
- Core-note support:
  - `tilegx_elf_grok_prstatus` parses signal, pid, and GPR area from a `NT_PRSTATUS` note, then creates a `.reg` pseudo-section.
  - `tilegx_elf_grok_psinfo` parses program name and command line from `NT_PRPSINFO`, trimming a trailing space.
- Target identity/config:
  - `ELF_ARCH`, `ELF_TARGET_ID`, `ELF_MACHINE_CODE`, `ELF_MAXPAGESIZE`, `ELF_COMMONPAGESIZE`
  - big- and little-endian vectors: `tilegx_elf64_be_vec`, `tilegx_elf64_le_vec`
- Backend hooks are almost entirely delegated to shared TILE-Gx entry points such as:
  - `tilegx_reloc_type_class`, `tilegx_reloc_name_lookup`, `tilegx_elf_link_hash_table_create`
  - `tilegx_elf_check_relocs`, `tilegx_elf_adjust_dynamic_symbol`, `tilegx_elf_relocate_section`
  - `tilegx_elf_finish_dynamic_symbol`, `tilegx_elf_finish_dynamic_sections`
- ELF backend policy bits:
  - GOT/PLT enabled, readonly PLT, PLT alignment `6` (64-byte L2 line), dynrelro enabled, RELA format, default non-exec stack.

Dependencies/integration role:
- Includes shared implementation headers `elfxx-tilegx.h` and `elf64-tilegx.h`; this file is mostly the target-registration shell around that common code.
- Integrates with generic `elf64-target.h` machinery to instantiate both endian variants.

Risks/study notes:
- Functional behavior is largely elsewhere; the local code mainly matters for core dump ABI offsets and backend macro wiring.
- The core-note parsing hardcodes Linux struct layout via constants from `elf64-tilegx.h`; layout drift would break debugger/corefile interoperability.
- Because nearly all interesting linker hooks are delegated, effective study of relocation/link semantics requires the shared TILE-Gx implementation, not this file alone.

## `sources/binutils-gdb/bfd/elf64-tilegx.h`
Purpose: Small ABI-layout header for TILE-Gx Linux core dump note parsing. It defines sizes and field offsets used by `elf64-tilegx.c`.

Important symbols/configuration:
- `TILEGX_PRSTATUS_SIZEOF`, `TILEGX_PRSTATUS_OFFSET_PR_CURSIG`, `TILEGX_PRSTATUS_OFFSET_PR_PID`, `TILEGX_PRSTATUS_OFFSET_PR_REG`
- `TILEGX_PRPSINFO_SIZEOF`, `TILEGX_PRPSINFO_OFFSET_PR_FNAME`, `TILEGX_PRPSINFO_OFFSET_PR_PSARGS`
- `ELF_PR_PSARGS_SIZE`
- `TILEGX_GREGSET_T_SIZE`

Dependencies/integration role:
- Consumed directly by `tilegx_elf_grok_prstatus` and `tilegx_elf_grok_psinfo` to decode note payloads without depending on host C struct layouts.
- Acts as a stable ABI shim between Linux core dump format and BFD’s pseudo-section/core metadata generation.

Risks/study notes:
- Values are pure constants, so correctness depends entirely on matching the kernel/user ABI.
- This header is narrow but high-impact: wrong offsets would silently corrupt parsed core metadata and register extraction.
