# Research: sources/bpf-next/arch/powerpc/include/asm/nvram.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nvram.h`
- Purpose: PowerPC NVRAM partition/error-log interface definitions.
- Important symbols/config: `OOPS_HDR_VERSION`, `struct err_log_info`, `struct nvram_os_partition`, packed `struct oops_log_info`, platform-conditional APIs for pSeries/MMIO NVRAM, and partition CRUD/read-write helpers.
- Dependencies/integration: ties kernel error/oops logging, RTAS/pSeries support, and PowerMac XPRAM access into a shared NVRAM abstraction.
- Risks/study notes: partition offsets exclude `err_log_info` payload headers by contract; endian-qualified fields in log structs indicate firmware/on-media ABI.
