# Research: sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fadvise.h

Source group: `group-004542-5cd9263853a9`
Grouped report: `Docs/researches/groups/group-004542-5cd9263853a9_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/include/uapi/linux/fadvise.h`
- Purpose: defines the numeric `POSIX_FADV_*` advice constants for `posix_fadvise`-style interfaces.
- Important symbols/configuration: `POSIX_FADV_NORMAL`, `RANDOM`, `SEQUENTIAL`, `WILLNEED`, plus architecture-specific values for `DONTNEED` and `NOREUSE`.
- Dependencies: standalone except for preprocessor architecture check on `__s390x__`.
- Integration role: gives userspace and tracing code the canonical advice numbers needed to decode syscall arguments consistently across architectures.
- Risks: `POSIX_FADV_DONTNEED` and `POSIX_FADV_NOREUSE` are intentionally different on s390x, so hardcoding generic values in beautifiers or ABI tooling would misdecode traces there.
- Study notes: this is a small but architecture-sensitive header; the only real nuance is the s390x conditional.
