# Research: sources/bpf-next/drivers/md/dm-vdo/status-codes.c

Source group: `group-002090-a809c4b5107b`
Grouped report: `Docs/researches/groups/group-002090-a809c4b5107b_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/status-codes.c`
- Purpose: registers VDO-specific status codes with the shared error framework and maps internal codes back to kernel-facing errno values.
- Key symbols/configuration: `vdo_status_list[]`, `vdo_register_status_codes()`, `vdo_status_to_errno()`. The registration path uses `BUILD_BUG_ON` to keep enum count and string table aligned.
- Dependencies/integration: uses `errors.h` registration/stringification helpers and `logger.h` for fallback logging when unknown internal errors are coerced to `-EIO`.
- Risks/study notes: `vdo_status_to_errno()` treats `<= 0` as already-OS-consumable and `< 1024` as plain errno; all other unmapped VDO/UDS codes collapse to `-EIO`. That is simple but loses specificity outside a few hand-mapped cases.
