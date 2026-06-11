# Research: sources/bpf-next/drivers/scsi/fnic/fdls_fc.h

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fdls_fc.h`
Shared FC/FCoE helper header for FDLS code: constants, header field access macros, packed FC request/response wrappers, and protocol-size definitions.

- Purpose: provides the local FC framing vocabulary used by `fdls_disc.c` and FIP encapsulation code.
- Important symbols: frame-control constants (`FNIC_ELS_REQ_FCTL`, `FNIC_REQ_ABTS_FCTL`), login defaults (`FNIC_FC_B2B_CREDIT`, `FNIC_FC_B2B_RDF_SZ`), header setters/getters like `FNIC_STD_SET_S_ID`, `FNIC_STD_GET_OX_ID`, and validation helpers like `FNIC_FC_FRAME_TYPE_ELS`.
- Structs: thin `__packed` wrappers over kernel FC protocol structs, such as `fc_std_flogi`, `fc_std_els_prli`, `fc_std_rpn_id`, `fc_std_fdmi_rhba`, `fc_std_gpn_ft`, `fc_std_logo`.
- Dependencies: FC transport/UAPI headers (`fc_els.h`, `fc_fs.h`, `fc_ns.h`, `fc_gs.h`, `fc_ms.h`, `fc_fcoe.h`), min/max helpers, Ethernet headers.
- Integration role: isolates byte-level FC header manipulation so the main discovery code can build and parse frames with macros instead of raw offsets.
- Risks: macros operate on both struct values and pointers depending on callsite style; misuse is easy. The header relies on packed structs matching on-wire layout exactly.
- Study notes: understand the `FNIC_STD_SET_*` and `FNIC_FC_FRAME_*` macros before reading `fdls_disc.c`; they hide most of the header encoding/validation.
