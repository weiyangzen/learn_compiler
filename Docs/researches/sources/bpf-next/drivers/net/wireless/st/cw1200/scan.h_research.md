# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/scan.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/scan.h`
- Declares `struct cw1200_scan` and the scan/probe work APIs.
- The state object tracks the active request, current channel slice, SSID list, output power, status, in-progress flag, and delayed direct-probe workaround state.
- Integration role: embedded in `cw1200_common` and consumed by STA, PM, and scan callback paths.
- Study note: `probe_work` is not a generic TX path; it is explicitly a workaround for raw probe requests.
