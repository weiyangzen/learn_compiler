## `sources/binutils-gdb/gold/powerpc.cc` (chunk)

Purpose: this chunk implements the PowerPC/PowerPC64 `gold` linker backend’s later-stage relocation handling. It covers scan-time policy for global relocations, GC integration for `.opd` function descriptors, section finalization, ABI attribute merging, relocatable-link relocation rewriting, and the actual relocation writer/applier for many PPC/PPC64 relocation types including TLS, TOC/GOT, PLT/stub, and newer Power10 PC-relative forms.

Important symbols and configuration:
- `Target_powerpc<size, big_endian>` is the central target backend template; most logic here is specialized by `size` (`32`/`64`) and endianness.
- `scan_relocs`, `gc_process_relocs`, `relocate_section`, and `Relocate::relocate` form the main pipeline: scan relocations, record linker-side artifacts, then apply/emit relocations.
- `.opd` handling is a major PPC64 ELFv1 concern:
  - `do_gc_add_reference`, `do_gc_mark_symbol`, `do_function_location`, `symval_for_branch`
  - `Global_symbol_visitor_opd` clears symbols defined on discarded `.opd` entries.
- TOC/GOT/PLT state is driven through helpers like `got_section`, `rela_dyn_section`, `make_plt_entry`, `push_branch`, `stub_table`, `glink_section`, and `set_no_toc_opt`.
- TLS optimization state is encoded through `optimize_tls_gd`, `optimize_tls_ld`, `optimize_tls_ie`, `tprel_opt`, and relocation rewriting in both scan/apply and emit-relocs paths.
- Feature/config switches materially affecting behavior:
  - `output_is_position_independent()`
  - `abiversion() < 2` vs `>= 2` (ELFv1 vs ELFv2 behavior)
  - `toc_optimize()`, `toc_sort()`
  - `emit_relocs()`, `relocatable()`, `doing_static_link()`
  - `split_stack_adjust_size()`
  - `user_set_plt_localentry()`, `plt_localentry()`
  - `warn_mismatch()`

Dependencies and integration role:
- Relies heavily on `elfcpp` relocation/type constants and endian swap helpers.
- Uses generic `gold::*` relocation scanning/GC/emit infrastructure with PPC-specific strategy functors (`Scan`, `Classify_reloc`, `Powerpc_scan_relocatable_reloc`).
- Integrates with linker subsystems:
  - dynamic relocation sections (`Reloc_section`, `rela_dyn_`)
  - GOT/PLT/glink/stub tables
  - output layout/dynamic tags
  - garbage collection worklists
  - symbol table and ICF/folding
  - merged `.gnu.attributes`
- Power10 support is visible via `R_PPC64_*PCREL34`, `R_PPC64_PCREL_OPT`, and `set_power10_relocs()`; this also disables `--plt-localentry` when incompatible.

Risks and tricky behavior:
- The relocation switch logic is large and stateful; correctness depends on subtle interactions between scan-time decisions and apply-time patching.
- ELFv1 `.opd` descriptor indirection is easy to mishandle; GC and branch targets can be wrong if descriptor-to-entry translation is missed.
- TOC optimization mutates instruction streams after instruction-pattern checks; unsupported instruction encodings explicitly disable optimization and warn.
- TLS optimizations rewrite both relocation types and machine instructions; incorrect sequence recognition could silently miscompile.
- PLT/direct-call/stub decisions depend on ABI, PIC mode, branch range, `tocsave`, and even neighboring relocations/instructions.
- Attribute merging can escalate from adopting flags to hard errors/warnings for float, long double, vector ABI, and struct return mismatches.
- Split-stack patching (`do_calls_non_split`) assumes a specific prologue sequence and errors if it cannot match.

Study notes:
- Read this chunk as three layers: scan-time artifact creation, finalize/metadata emission, then relocate-time instruction rewriting.
- PPC64-specific complexity clusters around `.opd`, TOC, and ELFv1/ELFv2 divergence.
- Power10 PC-relative support is not just new relocation writers; it also enables peephole instruction fusion via `xlate_pcrel_opt`.
- `relocate_relocs` is worth comparing against `Relocate::relocate`: it preserves or rewrites relocation records for `-r`/`--emit-relocs`, mirroring many TLS transformations at metadata level rather than final code-patch level.
- The chunk is implementation-heavy and policy-heavy; tests for TLS, stub generation, TOC optimization, Power10 relocs, and `.opd` GC would be the highest-value companion material.
