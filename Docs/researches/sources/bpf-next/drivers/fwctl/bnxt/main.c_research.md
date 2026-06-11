# Research: sources/bpf-next/drivers/fwctl/bnxt/main.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fwctl/bnxt/main.c`
Purpose: BNXT implementation of the fwctl API, exposing selected HWRM firmware commands through the generic fwctl userspace interface.

Important symbols: `struct bnxtctl_uctx` stores per-open capabilities; `struct bnxtctl_dev` wraps `fwctl_device` plus `bnxt_aux_priv`. `bnxtctl_validate_rpc()` is the key policy table mapping many `HWRM_*` request types to minimum `fwctl_rpc_scope`; `bnxtctl_get_timeout()` special-cases slow NVM/reset commands; `bnxtctl_fw_rpc()` validates lengths, allocates a response buffer, serializes on `edev->en_dev_lock`, calls `bnxt_send_msg()`, and preserves firmware error payloads in `struct output`.

Dependencies/integration: depends on BNXT auxiliary bus plumbing, HSI command structs, `bnxt_send_msg()`, and fwctl core callbacks (`open_uctx`, `info`, `fw_rpc`). It registers as auxiliary device `"bnxt_en.fwctl"` and publishes `FWCTL_DEVICE_TYPE_BNXT`.

Risks/study notes: scope enforcement is explicit allowlisting by `req_type`; unknown commands are denied. Error handling intentionally returns response buffers even on command failure if firmware populated `error_code`, which matters for ABI consumers. The code assumes the caller-provided output buffer is at least `sizeof(struct output)` but otherwise lets the user choose response length.
