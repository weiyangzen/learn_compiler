# Research: sources/bpf-next/include/linux/ndctl.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/ndctl.h`
- Purpose: tiny internal wrapper over the ndctl UAPI, adding kernel-only constants.
- Important symbols: `ND_MIN_NAMESPACE_SIZE = PAGE_SIZE`.
- Dependencies/integration: includes `uapi/linux/ndctl.h`; used by libnvdimm code that needs the minimum namespace size constant in kernel space.
- Risks/study notes: almost no logic here; the main point is to keep kernel code aligned with UAPI definitions.
