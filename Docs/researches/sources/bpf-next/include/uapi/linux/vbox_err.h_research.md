# Research: sources/bpf-next/include/uapi/linux/vbox_err.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/vbox_err.h`
Purpose: shared VirtualBox status/error code namespace for guest-host interfaces.

- Important symbols: `VINF_SUCCESS`, `VINF_HGCM_ASYNC_EXECUTE`, and many negative `VERR_*` constants grouped around generic, filesystem, networking, and miscellaneous failures.
- Dependencies: none.
- Integration role: these codes are returned through VirtualBox guest ioctls and request headers instead of native Linux `errno` values.
- Risks: these are a distinct status space, so callers must not confuse `VERR_*` with kernel syscall return codes. Success is `0`, async success is positive, failures are negative.
- Study notes: this file is pure numeric ABI; higher-level structs in the VBox headers surface these values in fields like `rc`.
