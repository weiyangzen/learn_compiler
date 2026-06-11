# Research: sources/binutils-gdb/bfd/coffswap.h

Source group: `group-000093-9c67c965658b`
Grouped report: `Docs/researches/groups/group-000093-9c67c965658b_research.md`

## `sources/binutils-gdb/bfd/coffswap.h`
Purpose: inline/headerized generic COFF swapping routines between external on-disk structs and internal BFD structs. It exists as a header because exact struct layout and field widths are CPU/backend dependent.

Important symbols/configuration:
- Overridable `GET_*`/`PUT_*` macros abstract field width/endian differences for file headers, optional headers, section headers, relocs, symbols, aux entries, and line numbers.
- Swap functions:
  - Relocs: `coff_swap_reloc_in`, `coff_swap_reloc_out`, plus TICOFF v0 variants.
  - File header: `coff_swap_filehdr_in/out`.
  - Symbols and aux entries: `coff_swap_sym_in/out`, `coff_swap_aux_in/out`.
  - Line numbers: `coff_swap_lineno_in/out`.
  - Optional header: `coff_swap_aouthdr_in/out`.
  - Section header: `coff_swap_scnhdr_in/out`.
- Hooks like `COFF_ADJUST_*_PRE/POST` let backends patch behavior around generic swapping.
- Overflow guards in `coff_swap_scnhdr_out` clamp section reloc/lineno counts to format maxima and emit errors/warnings.

Dependencies and integration:
- Requires prior inclusion of `coff/internal.h` and a CPU-specific COFF header so `FILHDR`, `SYMENT`, `AUXENT`, `SCNHDR`, `AOUTHDR`, `RELOC`, `LINENO` match the target.
- Used by readers/writers in `coffgen.c`, `cofflink.c`, and backend-specific COFF code to centralize byte-order and layout conversion.

Risks:
- This file assumes matching constant sizes (`SYMNMLEN == E_SYMNMLEN`, etc.); mismatches are compile-time hard errors, not recoverable behavior.
- Many semantics are class/type dependent (`C_FILE`, `C_STAT`, `ISFCN`, `ISTAG`), so bad symbol classification upstream propagates into wrong aux decoding.
- Section-header overflow handling can return `0` from `coff_swap_scnhdr_out`, signaling write failure after partially filling the external struct.

Study notes:
- Treat this as the ABI boundary for COFF structs.
- The generic routines are intentionally macro-driven; backend ports customize by overriding width/access macros or `COFF_ADJUST_*` hooks rather than duplicating swap code.
