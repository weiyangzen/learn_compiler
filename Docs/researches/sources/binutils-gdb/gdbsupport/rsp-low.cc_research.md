# Research: sources/binutils-gdb/gdbsupport/rsp-low.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/rsp-low.cc`
Purpose: low-level Remote Serial Protocol encoding/decoding helpers for hex and escaped binary payloads.

Key symbols: `tohex`, `pack_nibble`, `pack_hex_byte`, `unpack_varlen_hex`, `hex2str`, overloaded `bin2hex`, `remote_escape_output`, `remote_unescape_input`; internal `ishex`, `needs_escaping`, `hexchars`.

Dependencies/integration: depends on `rsp-low.h`, `fromhex`, `gdb_byte`, `array_view`, and `error`.

Risks/study notes: escaping covers `'$'`, `'#'`, `'}'`, and `'*'`, which matters for both client and server packet correctness; `remote_unescape_input` errors on unmatched trailing escape or output overflow.
