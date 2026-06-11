# Research: sources/bpf-next/tools/arch/x86/intel_sdsi/intel_sdsi.c

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/intel_sdsi/intel_sdsi.c`
- Standalone admin tool for Intel On Demand / SDSi exposed via auxiliary-device sysfs. Core pieces are packed/binary-mirroring structs (`sdsi_regs`, `state_certificate`, `meter_certificate`, `license_blob_content`), device wrapper `struct sdsi_dev`, command enum, and command handlers for listing devices, reading socket registers, dumping state/meter certificates, and provisioning AKC/CAP blobs.
- Depends on libc/POSIX APIs plus a very specific sysfs layout under `/sys/bus/auxiliary/devices/`. Integration is file-oriented: the tool `chdir()`s into a device directory and reads/writes files like `registers`, `state_certificate`, `meter_certificate`, `provision_akc`, and `provision_cap`.
- Risks/study notes: parsing assumes host endianness/bitfield layout matches the sysfs binary format; validation is partial and mostly size-based; the code changes process CWD repeatedly; `sdsi_create_dev()` opens a directory without a matching `closedir()`, and there is at least one obvious presentation bug (`"On Demand"` printed twice). Good study sequence is `sdsi_create_dev()` -> `sdsi_update_registers()` -> the three command families (info, cert parsing, provisioning).
