# Research: sources/bpf-next/arch/s390/include/asm/ccwdev.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/ccwdev.h`
Purpose/role: driver-facing API for channel-attached CCW devices. It defines match helpers/macros, `struct ccw_device`, `struct ccw_driver`, option flags, and the large control/start/halt/resume/query API surface.

Dependencies/integration: sits on top of CIO/CHSC/FCX and Linux device model types. Risks/study notes: many interfaces are async and interrupt-driven via `handler`, the ID matching logic is field-mask based, and the visible header contains a duplicate declaration of `ccw_device_tm_start_key()`.
