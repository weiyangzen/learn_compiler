# Research: sources/bpf-next/security/integrity/platform_certs/efi_parser.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/platform_certs/efi_parser.c`
- Purpose: generic parser for EFI signature lists (ESL) that iterates typed sublists and dispatches each element to a handler chosen by GUID.
- Important symbols: `parse_efi_signature_list()` validates list sizes, header sizes, element sizes, overrun conditions, and handler selection via `get_handler_for_guid()`.
- Dependencies/config: consumes EFI structure types and handler typedefs from `<linux/efi.h>`.
- Integration role: shared parsing engine behind UEFI, PowerPC secvar, and other platform certificate loaders.
- Risks/study notes: returns `-EBADMSG` on malformed lists but cannot propagate errors from handlers by design; the code assumes handlers are side-effect only and non-failing.
