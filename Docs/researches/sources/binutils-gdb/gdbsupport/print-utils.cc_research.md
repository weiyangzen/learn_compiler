# Research: sources/binutils-gdb/gdbsupport/print-utils.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/print-utils.cc`
Purpose: thread-local circular-buffer formatting helpers for integers, addresses, and radix conversions.

Key symbols: `get_print_cell`, private `decimal2str`, `octal2str`; public `pulongest`, `plongest`, `phex_ulongest`, `phex_nz_ulongest`, `hex_string`, `hex_string_custom`, `int_string`, `core_addr_to_string`, `core_addr_to_string_nz`, `host_address_to_string_1`.

Dependencies/integration: depends on `print-utils.h`, `xsnprintf`, `internal_error`, translation macro `_`, and types like `ULONGEST`, `LONGEST`, `CORE_ADDR`.

Risks/study notes: results are only stable until later formatting calls in the same thread; implementation is width-sensitive and manually chunks decimal/octal to avoid library-format limitations; `hex_string_custom` asserts buffer capacity.
