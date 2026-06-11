# Research: sources/binutils-gdb/gas/atof-generic.c

Source group: `group-000171-5f0beacdfb41`
Grouped report: `Docs/researches/groups/group-000171-5f0beacdfb41_research.md`

## `sources/binutils-gdb/gas/atof-generic.c`
- Converts decimal textual floating-point literals into GAS’s generic internal `FLONUM_TYPE` representation for later target-specific encoding.
- Important logic: front-end parsing in `atof_generic`, handling of `nan`/`inf`, decimal/exponent scanning, truncation of excess digits, conversion of digit strings into `LITTLENUM_TYPE` bignums, and scaling by powers of ten via `flonum_*` helpers.
- Dependencies: `as.h`, `safe-ctype.h`, `limits.h`, `flag_m68k_mri`, `LITTLENUM_*` constants, and external flonum tables/functions such as `flonum_positive_powers_of_ten`, `flonum_multip`, `flonum_copy`.
- Integration role: this is the target-independent numeric parser used before architecture-specific float packing (`ieee_md_atof`, `vax_md_atof`, etc.).
- Risks: arithmetic is intentionally approximate beyond a capped useful-digit count; exponent overflow is tracked but the function still does substantial work; MRI mode changes accepted underscore handling; memory management is manual for temporary big-number buffers.
- Study notes: the key split is “parse decimal string” then “convert digits to binary integer” then “multiply by binary power-of-ten representation”.
