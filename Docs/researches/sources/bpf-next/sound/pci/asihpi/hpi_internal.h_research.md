# Research: sources/bpf-next/sound/pci/asihpi/hpi_internal.h

Source group: `group-004236-d38fb8495526`
Grouped report: `Docs/researches/groups/group-004236-d38fb8495526_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpi_internal.h`
- Purpose: core internal ABI for HPI messages/responses, adapter resources, control-cache record formats, DMA buffer descriptors, and backend entry-point declarations.
- Important symbols/configuration: defines object/function IDs, `struct hpi_message` and `struct hpi_response`, stream/control/mixer payload unions, `struct hpi_hostbuffer_status`, `struct hpi_pci`, and compact control-cache structs. `compile_time_assert` guards ABI sizes such as message buffers and DSP code headers.
- Dependencies/integration: included nearly everywhere; backends depend on exact field layout for transport, while cache code in `hpicmn.c` depends on the cache structs here. Also declares OS hooks from `hpios.h`.
- Risks/study notes: many structures are wire-format or DSP/shared-memory ABI, so packing/alignment changes are high risk. There is explicit 32-bit compatibility handling for stream data pointers. Function/object enums are dense and backend dispatch relies on them staying stable.
