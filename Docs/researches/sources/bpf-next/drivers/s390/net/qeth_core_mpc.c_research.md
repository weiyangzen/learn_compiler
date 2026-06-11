# Research: sources/bpf-next/drivers/s390/net/qeth_core_mpc.c

Source group: `group-003162-47c7de70848c`
Grouped report: `Docs/researches/groups/group-003162-47c7de70848c_research.md`

## `sources/bpf-next/drivers/s390/net/qeth_core_mpc.c`
- Purpose: data-and-lookup companion for the MPC/IPA protocol layer. It supplies static binary command templates for IDX/MPC exchanges and string lookup tables for IPA command names and return-code diagnostics.
- Important symbols/configuration: template byte arrays `IDX_ACTIVATE_READ`, `IDX_ACTIVATE_WRITE`, `CM_ENABLE`, `CM_SETUP`, `ULP_ENABLE`, `ULP_SETUP`, `DM_ACT`, and `IPA_PDU_HEADER` are the fixed wire-format payload skeletons later patched in `qeth_core_main.c`. Diagnostic helpers are `qeth_get_ipa_msg()` and `qeth_get_ipa_cmd_name()`, backed by per-command return-code maps and a default fallback map.
- Dependencies: includes only [`qeth_core_mpc.h`](sources/bpf-next/drivers/s390/net/qeth_core_mpc.h) plus minimal kernel headers; all enum values and offset macros come from that header.
- Integration role: `qeth_core_main.c` depends on these constant blobs to construct control-plane traffic without rebuilding the entire MPC message format programmatically, and uses the lookup helpers for debuggable logging of IPA replies and unsolicited events.
- Risks: the binary blobs are opaque magic constants. Correctness depends on exact alignment with the offset macros in the header and with hardware protocol expectations. The return-code message maps are intentionally partial; unknown or context-overloaded codes fall back to generic text.
- Study notes: treat this file as protocol fixtures, not logic. The real meaning of each byte sequence is expressed indirectly by the patch-up macros in `qeth_core_mpc.h` and the send/finalize routines in `qeth_core_main.c`.
