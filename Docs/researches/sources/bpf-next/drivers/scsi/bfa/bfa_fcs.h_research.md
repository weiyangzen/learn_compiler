# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcs.h

Source group: `group-003183-3d4a9df89213`
Grouped report: `Docs/researches/groups/group-003183-3d4a9df89213_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcs.h`
- Purpose: primary FCS interface/header defining the control-plane object model for fabrics, lports, vports, rports, namespace/SCN/FDMI/MS helpers, and FCS-side ITNIM abstractions.
- Important symbols/configuration: global FCS constants (`BFA_FCS_MAX_RPORT_LOGINS`, `BFA_FCS_RETRY_TIMEOUT`, `BFA_FCS_RPORT_DEF_DEL_TIMEOUT`), event enums for multiple state machines (fabric, lport, vport, rport, ITNIM, NS/SCN/MS/FDMI), and many accessor macros for port/fabric identity and topology.
- Core structures: `bfa_fcs_s` is the top-level FCS container; `bfa_fcs_fabric_s` owns base fabric state plus vport/VF lists and LPS handle; `bfa_fcs_lport_s` models a logical port with topology-specific union data; `bfa_fcs_rport_s` models remote ports and owns `struct bfa_fcs_itnim_s *itnim`; `bfa_fcs_itnim_s` bridges FCS rport state to HAL `struct bfa_itnim_s`.
- Dependencies: includes core BFA defs/modules plus FC protocol headers. The header is the contract between `bfa_fcs.c`, `bfa_fcs_fcpim.c`, other FCS submodules, and bfad callbacks such as `bfa_fcb_itnim_alloc/free/online/offline`.
- Integration role: exposes the APIs used to attach/start/stop FCS, look up ports and rports, manage vports, deliver unsolicited frames, and query or mutate FCS-side ITNIM state. It is the key map for how discovery/login/session management layers hand off to HAL FCP initiator code.
- Risks/study notes: the header mixes many independent subsystems, so the event enums and struct ownership pointers are the main navigation aids. Several helpers assume base-fabric-only VF lookup today (`bfa_fcs_vf_lookup()` in `bfa_fcs.c` returns only the base fabric for `FC_VF_ID_NULL`), which suggests limited visible VF implementation in this subset.
