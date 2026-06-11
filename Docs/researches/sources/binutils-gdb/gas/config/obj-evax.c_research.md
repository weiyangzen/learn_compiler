# Research: sources/binutils-gdb/gas/config/obj-evax.c

Source group: `group-000174-e2006f0ecffe`
Grouped report: `Docs/researches/groups/group-000174-e2006f0ecffe_research.md`

## `sources/binutils-gdb/gas/config/obj-evax.c`
Implements EVAX/OpenVMS Alpha object-format hooks for GAS: `.weak` parsing, symbol-private data initialization, late symbol/fixup rewriting, and EVAX-specific name shortening. Important symbols are `obj_pseudo_table`, `evax_symbol_new_hook`, `evax_frob_symbol`, `evax_frob_file_before_adjust`, `evax_frob_file_before_fix`, and `evax_shorten_name`; the latter preserves `$<nnn>..` prefixes and `..xx` suffixes while truncating long names with a CRC/checksum scheme capped by `MAX_LABEL_LENGTH`. Integration depends on GAS core symbol/fixup APIs, BFD symbols/relocs, VMS-specific `evax_private_udata_struct`, and globals like `alpha_link_section` / `alpha_linkage_fixup_root`; main risks are heavy reliance on late symbol state (`X_add_symbol` on resolved equates), abort paths if linkage partner symbols are missing, and use of static buffers in the truncation helpers, so study the lifecycle of function entry symbols and linkage fixups first.
