# Research: sources/bpf-next/drivers/scsi/bfa/bfa_fcbuild.h

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcbuild.h`
- Purpose: public interface for the FC frame builder/parser helpers, plus a few small utility macros and FC-speed conversion helpers.
- Important symbols/config: `wwn_is_equal`, `fc_roundup`, `fc_get_ctresp_pyld_len()`, `fc_rpsc_operspeed_to_bfa_speed()`, `fc_bfa_speed_to_rpsc_operspeed()`, and `enum fc_parse_status`; it declares the builder surface exported from `bfa_fcbuild.c`.
- Dependencies: includes `bfad_drv.h`, `bfa_fc.h`, and `bfa_defs_fcs.h`.
- Integration role: this header is the contract higher FCS/login/discovery code will include to build FC link-service and management frames.
- Risks: `fc_get_ctresp_pyld_len()` assumes the caller already validated `resp_len >= sizeof(struct ct_hdr_s)`; `wwn_is_equal` relies on raw memory equality of `wwn_t`; the header advertises a broader builder surface than is visible in this subset, so callers depend on external implementations beyond the shown file.
- Study notes: the speed-conversion helpers are a good bridge between protocol-level RPSC values and driver-level `enum bfa_port_speed`; the `fc_parse_status` enum is richer than the simple success/failure checks used by the visible parsers.
