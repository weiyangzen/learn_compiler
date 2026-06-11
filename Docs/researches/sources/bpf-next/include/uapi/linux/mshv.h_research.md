# Research: sources/bpf-next/include/uapi/linux/mshv.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/mshv.h`
- Purpose: Extensive UAPI for `/dev/mshv` and derived fds, exposing Microsoft Hyper-V partition, VP, VTL, interrupt, memory, and hypercall control surfaces.
- Important symbols/deps: Major ABIs include `mshv_create_partition{,_v2}`, `mshv_user_mem_region`, `mshv_user_irqfd`, `mshv_user_ioeventfd`, `mshv_root_hvcall`, `mshv_run_vp`, `mshv_get_set_vp_state`, plus many VTL/VMBus structs and IOCTLs grouped by fd type.
- Integration/risk/study notes: This is a complex ioctl ABI with strong alignment/MBZ requirements, flexible arrays, arch-conditional fields (`pt_disabled_xsave`), mmap offsets, and reused ioctl numbers across different fd types; study per-fd namespaces and required call ordering before trying to reason about behavior.
