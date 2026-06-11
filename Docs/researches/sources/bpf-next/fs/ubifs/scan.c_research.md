# Research: sources/bpf-next/fs/ubifs/scan.c

Source group: `group-003678-3fa425341aa4`
Grouped report: `Docs/researches/groups/group-003678-3fa425341aa4_research.md`

## `sources/bpf-next/fs/ubifs/scan.c`
- Purpose: generic LEB scanner that classifies bytes as valid nodes, pad bytes, empty space, or corruption, and builds `ubifs_scan_leb` metadata for replay, GC, and diagnostics.
- Key symbols/config: `scan_padding_bytes()`, `ubifs_scan_a_node()`, `ubifs_start_scan()`, `ubifs_scan()`, `ubifs_add_snod()`, `ubifs_scan_destroy()`, scan result codes like `SCANNED_EMPTY_SPACE`, `SCANNED_A_NODE`, `SCANNED_A_BAD_PAD_NODE`.
- Dependencies/integration: uses `ubifs_leb_read()`, `ubifs_check_node()`, and key extraction helpers; produced scan lists are consumed by journal replay/GC/index-gap logic.
- Risks: padding rules are strict (must be `UBIFS_PADDING_BYTE` and 8-byte aligned); pad nodes are separately validated against LEB bounds; after node scanning, remaining empty space must be all `0xff` and min-I/O aligned or the scan returns `-EUCLEAN`.
- Study notes: `ubifs_start_scan()` intentionally tolerates `-EBADMSG` because node CRCs/hashes provide stronger validation; `sleb->endpt` is aligned up to `min_io_size`, which matters for later write positioning.
