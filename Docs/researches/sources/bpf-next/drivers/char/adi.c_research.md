# Research: sources/bpf-next/drivers/char/adi.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/adi.c`
- Purpose: SPARC64 privileged ADI/MCD tag character driver exposing version/tag bytes via a misc device.
- Important symbols: inline assembly helpers `read_mcd_tag()` / `set_mcd_tag()` using `ASI_MCD_REAL`, file ops `adi_read()`, `adi_write()`, `adi_llseek()`, miscdevice `adi_miscdev`, module init/exit.
- Dependencies: SPARC-specific ADI helpers (`adi_capable()`, `adi_blksize()`), miscdevice core, user-copy APIs, exception-table assembly fixups.
- Integration role: registers a simple misc char device named after `KBUILD_MODNAME` when ADI is supported, allowing privileged userland to read/write tag bytes at block-granular offsets.
- Risks: direct privileged memory-tag access is inherently sensitive; `adi_read()` loops until `count` using temporary buffering and multiplies file offset by `adi_blksize()`, so callers must understand address semantics; write path issues a global sync barrier only at the end.
- Study notes: the exception-table assembly is central: failed ASI loads/stores convert machine faults into `-EFAULT` instead of crashing.
