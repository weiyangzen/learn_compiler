# Research: sources/bpf-next/tools/include/uapi/linux/seg6_local.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/include/uapi/linux/seg6_local.h`
- Purpose: UAPI for SRv6 local processing attributes and action identifiers used in netlink configuration.
- Important symbols: `SEG6_LOCAL_*` attribute enum, `SEG6_LOCAL_ACTION_*` action IDs (`END`, `END_X`, `END_DT6`, `END_BPF`, etc.), nested BPF attributes `SEG6_LOCAL_BPF_PROG*`.
- Dependencies: `<linux/seg6.h>`.
- Integration role: paired with rtnetlink route encap attributes to configure SRv6 local endpoints and BPF-assisted behaviors.
- Risks: action IDs are ABI; interpreting which ancillary attributes are legal depends on action type, but that validation is not expressed here.
- Study notes: useful mental split is “SRH wire format” in `seg6.h` versus “netlink-configured endpoint behavior” here.
