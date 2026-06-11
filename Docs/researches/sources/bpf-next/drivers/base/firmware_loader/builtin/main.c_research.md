# Research: sources/bpf-next/drivers/base/firmware_loader/builtin/main.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/firmware_loader/builtin/main.c`
- Purpose: runtime accessors for firmware blobs linked into the kernel image.
- Important symbols: `struct builtin_fw`, `firmware_request_builtin()`, `firmware_request_builtin_buf()`, `firmware_is_builtin()`, and linker symbols `__start_builtin_fw` / `__end_builtin_fw`.
- Dependencies: generated `.builtin_fw` section entries from the builtin Makefile and standard `struct firmware`.
- Integration role: fast path used before filesystem/sysfs fallback in the main firmware loader; also supports early/no-allocation consumers.
- Risks / study notes: built-in firmware does not require `release_firmware()` ownership of the data buffer itself; `firmware_request_builtin_buf()` can fail if caller-provided storage is too small.
