# Research: sources/binutils-gdb/gold/tilegx.cc

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/tilegx.cc`
- Purpose: full TILE-Gx target backend for gold: target registration, relocation scanning/application, GOT/PLT construction, TLS optimization, IFUNC/IRELATIVE handling, and incremental-link support.
- Important symbols/configuration: constants `TILEGX_GOT_RESERVE_COUNT`, `TILEGX_GOTPLT_RESERVE_COUNT`, `TILEGX_INST_BUNDLE_SIZE`; major classes `Output_data_plt_tilegx`, `Target_tilegx`, `Tilegx_relocate_functions`, `Target_selector_tilegx`; per-ABI `tilegx_info` specializations for 32/64-bit and LE/BE; `plt_entry_size = 40`.
- Dependencies: core gold subsystems (`Layout`, `Symbol_table`, `Output_data_got`, `Output_data_reloc`, `Copy_relocs`, `tls`, GC/ICF helpers), ELF constants/types from `elfcpp`, and target-specific enums from `tilegx.h`.
- Integration role: this is the linker’s TILE-Gx policy layer. `scan_relocs` decides what sections/relocs/PLT/GOT state must exist; `Relocate::relocate` applies static relocations; target selectors instantiate the backend for matching ELF machine/endianness/class.
- Notable implementation points: hand-coded PLT stubs and first-entry bytes; `.got`, `.got.plt`, `.rela.dyn`, and `.rela.plt` ordering rules; IFUNC uses `R_TILEGX_IRELATIVE` where possible; TLS has an explicit relaxation state machine (`TLSOPT_NONE/TO_IE/TO_LE`) and opcode rewriting in `tls_relax`; relocation behavior is table-driven through large `howto[]` arrays.
- Risks: several visible `FIXME`/unsupported paths (`TLS_DESC`, incremental IRELATIVE note, `__tls_get_addr` hack); correctness depends on delicate instruction-bit patching and section-order invariants; many branches distinguish PIC/shared/static/final-value-known, which is easy to regress.
- Study notes: start with `Target_tilegx::Scan::{local,global}`, then `optimize_tls_reloc`, then `Relocate::relocate`; PLT/GOT layout is encoded in `got_section`, `make_plt_section`, `fill_plt_entry`, and `do_write`.
