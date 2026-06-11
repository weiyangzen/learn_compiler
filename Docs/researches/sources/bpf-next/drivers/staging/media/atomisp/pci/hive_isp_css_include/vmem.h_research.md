# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/vmem.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/vmem.h`
VMEM wrapper header with the standard `__INLINE_VMEM__` public/private split and `vmem_local.h` dependency. It exists to centralize VMEM API inclusion per target. Actual VMEM operations are not visible in this subset.
