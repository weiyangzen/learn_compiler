# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_execution.c

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_execution.c`
Purpose: HDCP 1.x execution-side logic for individual states on HDMI/DVI and DP.

Important symbols/configuration: local validators/checkers (`validate_bksv`, `check_ksv_ready`, DP capability/R0'/link-integrity/reauth/device-count helpers), per-state execution functions (`wait_for_active_rx`, `exchange_ksvs`, `computations_validate_rx_test_for_repeater`, `authenticated`, `wait_for_ready`, `read_ksv_list`, DP-specific `determine_rx_hdcp_capable_dp`, `wait_for_r0_prime_dp`, `authenticated_dp`), shared action wrapper `mod_hdcp_execute_and_set`, and public dispatchers `mod_hdcp_hdcp1_execution` / `_dp_execution`.

Dependencies/integration: operates on `struct mod_hdcp`, uses DDC/PSP helpers declared in `hdcp.h`, and feeds transition inputs for later state transitions.

Risks: `validate_bksv` casts a copied 5-byte BKSV buffer through `uint64_t *`, which is layout/alignment-sensitive though padded locally; many checks encode protocol policy directly from DP/HDCP helper macros; behavior is event-type sensitive and marks unexpected events rather than recovering.

Study notes: this file only executes actions and records PASS/FAIL inputs. State advancement is deferred to the separate transition files not shown here.
