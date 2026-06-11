# Research: sources/bpf-next/drivers/staging/media/av7110/av7110_ipack.h

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/av7110/av7110_ipack.h`
Minimal public interface for the repacker: init/reset/repack/free/flush around `struct ipack` (defined elsewhere in `dvb_filter.h`). Dependency surface is intentionally tiny; the real semantics live in the `.c` file and shared struct definition. Risk/study note: include order matters because this header does not declare `struct ipack` itself.
