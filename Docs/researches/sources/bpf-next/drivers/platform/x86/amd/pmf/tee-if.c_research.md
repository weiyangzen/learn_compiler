# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/tee-if.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/tee-if.c`
- Purpose: connects AMD PMF “Smart PC” policy binaries to an AMD TEE trusted application, periodically enacts returned policy actions, and exposes debug policy sideloading under debug builds.
- Important symbols: module params `pb_actions_ms` and `pb_side_load`; TEE setup/teardown in `amd_pmf_tee_init()` / `amd_pmf_tee_deinit()`; policy lifecycle in `amd_pmf_start_policy_engine()`, `amd_pmf_invoke_cmd_init()`, `amd_pmf_invoke_cmd_enact()`; action executor `amd_pmf_apply_policies()`.
- Dependencies: Linux TEE client API (`tee_client_open_context`, `tee_client_invoke_func`, shared memory APIs), PMF command transport, delayed work (`pb_work`), input subsystem for synthesized events, debugfs when `CONFIG_AMD_PMF_DEBUG` is enabled.
- Integration role: this is the dynamic-policy side of PMF. It validates and loads a firmware policy blob, initializes the TA, periodically sends telemetry inputs, applies returned power/thermal/BIOS-output actions, and optionally emits input key events for system-state actions.
- Risks: `amd_wbrf`-style defensive validation is missing in some places here too: many TA outputs are trusted after only basic status checks; the design relies on magic size adjustments (`header->length + 512`); repeated delayed work rescheduling means bad policy/action loops can persist until deinit; debug sideloading replaces `policy_buf` at runtime and can radically change behavior.
- Study notes: `prev_data` is a write-suppression cache, preventing redundant firmware commands. The action switch covers SPL/SPPT/FPPT/STT/P3T/PMF_PPT, synthetic sleep/suspend/screenlock events, and up to 10 BIOS outputs.
