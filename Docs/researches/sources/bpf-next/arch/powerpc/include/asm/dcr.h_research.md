# Research: sources/bpf-next/arch/powerpc/include/asm/dcr.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dcr.h`
Purpose: top-level DCR API wrapper enabled under `CONFIG_PPC_DCR`. It aliases the native implementation and exposes DT resource helpers.
Key symbols/config: `dcr_host_t`, `dcr_map/read/write/unmap`, `DCR_MAP_OK`, `dcr_resource_start/len()`.
Integration/risk/study: Thin integration layer; behavior lives in `dcr-native.h`.
