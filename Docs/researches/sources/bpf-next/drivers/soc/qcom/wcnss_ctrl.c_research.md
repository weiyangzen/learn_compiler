# Research: sources/bpf-next/drivers/soc/qcom/wcnss_ctrl.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/wcnss_ctrl.c`
Purpose: RPMSG control plane for WCNSS bring-up: query firmware version, upload NV binary in fragments, wait for cold-boot completion, then populate child devices.

Important symbols/configuration: `struct wcnss_ctrl` holds the RPMSG endpoint and completions. `wcnss_ctrl_smd_callback()` handles `WCNSS_VERSION_RESP`, `WCNSS_DOWNLOAD_NV_RESP`, and `WCNSS_CBC_COMPLETE_IND`. `wcnss_request_version()` sends a header-only request. `wcnss_download_nv()` loads `firmware-name` or default `NVBIN_FILE`, fragments into `NV_FRAGMENT_SIZE` payloads, and waits for final ACK. `qcom_wcnss_open_channel()` exports helper creation of secondary RPMSG endpoints.

Dependencies/integration: Uses RPMSG transport, firmware loader, DT child population, and downstream users of exported `qcom_wcnss_open_channel()`.

Risks/study notes: Fragment send loop only waits for one completion after all fragments, so protocol assumes a single final response. No `reinit_completion()` before requests; probe currently issues each flow once, so it works, but repeated reuse would need care. Pointer arithmetic on `const void *data` relies on compiler extension common in kernel code.
