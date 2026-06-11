# Research: sources/bpf-next/drivers/net/wireless/st/Kconfig

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/Kconfig`
- Introduces the `WLAN_VENDOR_ST` menu gate for STMicroelectronics wireless drivers.
- The only visible integration is `source "drivers/net/wireless/st/cw1200/Kconfig"`, so this subtree currently exposes CW1200 configuration only.
- Dependency role is purely Kconfig/menu structure; no build objects are selected here directly.
- Study note: disabling `WLAN_VENDOR_ST` only hides vendor questions, matching common kernel wireless menu structure.
