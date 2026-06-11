# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_private.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_input_system_private.h`
Inline/private register-access helpers for the 2400 input system and receiver. Functions compute MMIO addresses from global base arrays and offsets, guard with `assert`, and call `ia_css_device_{load,store}_uint32`. This is the low-level implementation layer behind the public input-system API; risk is that safety is assert-only, so invalid IDs in non-debug builds may hit bad MMIO.
