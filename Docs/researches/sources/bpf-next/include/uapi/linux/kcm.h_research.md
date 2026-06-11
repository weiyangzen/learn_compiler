# Research: sources/bpf-next/include/uapi/linux/kcm.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/kcm.h`
Purpose: minimal UAPI for Kernel Connection Multiplexor socket attachment and cloning. Important symbols: `kcm_attach`, `kcm_unattach`, `kcm_clone`, `SIOCKCMATTACH/UNATTACH/CLONE`, `KCMPROTO_CONNECTED`, and socket option `KCM_RECV_DISABLE`. Dependencies/integration: assumes socket ioctl namespace constants like `SIOCPROTOPRIVATE` come from surrounding socket headers; used to bind transport sockets into a KCM mux. Risks/study notes: header is intentionally thin; most semantics live in socket layer behavior not exposed here.
