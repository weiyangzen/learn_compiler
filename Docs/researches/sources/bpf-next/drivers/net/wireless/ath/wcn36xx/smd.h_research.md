# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/smd.h

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/smd.h`
- Purpose: public SMD/HAL interface header for the WCN36xx driver, exposing buffer/time constants, minimal response structs, indication queue node layout, and all control-path entry points implemented in `smd.c`.
- Important symbols/config: `WCN36XX_NV_FRAGMENT_SIZE`, `WCN36XX_HAL_BUF_SIZE`, `HAL_MSG_TIMEOUT`, `enum wcn36xx_fw_msg_result`, and flexible `struct wcn36xx_hal_ind_msg`.
- Dependencies/integration: includes `wcn36xx.h`, forward-declares `struct rpmsg_device`, and forms the callable boundary used by the rest of the driver for firmware operations.
- Risks/study notes: this header is ABI-adjacent because many functions map 1:1 to firmware commands; size constants and packed response expectations must stay aligned with `hal.h` definitions.
