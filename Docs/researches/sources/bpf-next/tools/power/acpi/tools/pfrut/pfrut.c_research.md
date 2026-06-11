# Research: sources/bpf-next/tools/power/acpi/tools/pfrut/pfrut.c

Source group: `group-004564-939cbf174f10`
Grouped report: `Docs/researches/groups/group-004564-939cbf174f10_research.md`

## `sources/bpf-next/tools/power/acpi/tools/pfrut/pfrut.c`
Purpose: root-only utility for platform firmware runtime update staging/activation and telemetry retrieval via `/dev/acpi_pfr_update0` and `/dev/acpi_pfr_telemetry0`.

Important symbols/configuration: option parser supports update actions (`--load`, `--stage`, `--activate`, `--update`, `--query`, `--setrev`) and telemetry (`--getloginfo`, `--type`, `--level`, `--read`, `--setrevlog`); validation helpers restrict log levels/types/revisions; firmware capsule is mmapped and written to the update device; telemetry is fetched via ioctls and optional mmap.

Dependencies: Linux ioctl/mmap APIs, `uuid/uuid.h`, and PFR UAPI structures/ioctls from `pfrut.h`.

Integration role: userspace ABI exerciser for the kernel PFR drivers, including both control plane and log retrieval.

Risks/study notes: global mutable CLI state is loose; `PFRT_LOG_IOC_SET_INFO` is called even if no telemetry fields were explicitly changed, with unset fields initialized to `-1`, so driver semantics matter; output treats telemetry as a NUL-terminated string after copying arbitrary bytes, which may be wrong for binary logs.
