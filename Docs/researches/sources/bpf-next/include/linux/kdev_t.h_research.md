# Research: sources/bpf-next/include/linux/kdev_t.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kdev_t.h`
- Purpose: kernel helpers for encoding/decoding `dev_t` major/minor numbers across old/new filesystem formats.
- Important symbols: `MINORBITS`, `MINORMASK`, `MAJOR()`, `MINOR()`, `MKDEV()`, `old_*`, `new_*`, `huge_*`, `sysv_*`, `print_dev_t()`, `format_dev_t()`.
- Dependencies: UAPI `kdev_t.h`.
- Integration role: shared ABI helpers for filesystem metadata encoding, proc/sysfs display, and legacy compatibility paths.
- Risks: different on-disk encodings have different range limits; callers must pick the matching scheme for the target filesystem or ABI.
- Study notes: `new_encode_dev()` packs split minor bits around the major field; it is not a simple concatenation.
