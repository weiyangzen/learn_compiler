# Research: sources/bpf-next/sound/soc/qcom/qdsp6/q6prm.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/qcom/qdsp6/q6prm.c`
- Purpose: implements the Q6 Proxy Resource Manager transport over GPR/APM for hardware-core votes and LPASS clock request/release.
- Key symbols: `struct q6prm` stores `gpr_device_t`, waitqueue, response buffer, mutex; request packet structs wrap `apm_module_param_data`; exported APIs are `q6prm_vote_lpass_core_hw()`, `q6prm_unvote_lpass_core_hw()`, `q6prm_set_lpass_clock()`.
- Command flow: `q6prm_set_hw_core_req()`, `q6prm_request_lpass_clock()`, and `q6prm_release_lpass_clock()` allocate APR/GPR packets with `audioreach_alloc_cmd_pkt()`, fill `PARAM_ID_RSC_*`, then synchronously wait via `audioreach_send_cmd_sync()`.
- Integration: GPR driver match is `"qcom,q6prm"`; `prm_probe()` defers until `q6apm_is_adsp_ready()` then populates child OF devices, which is how the separate clock driver appears under PRM.
- Risks / study notes: `client_name`/`client_handle` are ignored in vote APIs, so this implementation behaves like a simple on/off vote wrapper; release path ignores most clock parameters except ID; response handling only watches two opcodes.
