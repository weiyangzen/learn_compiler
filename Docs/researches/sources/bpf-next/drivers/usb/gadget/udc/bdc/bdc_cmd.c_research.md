# Research: sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_cmd.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bdc/bdc_cmd.c`
- Purpose: encapsulates BDC command-processor transactions for endpoint/device management and wake notifications.
- Important symbols: low-level `bdc_issue_cmd()` and `bdc_submit_cmd()`; exported helpers `bdc_config_ep`, `bdc_dconfig_ep`, `bdc_ep_bla`, `bdc_address_device`, `bdc_function_wake[_fh]`, `bdc_ep_set_stall`, `bdc_ep_clear_stall`, `bdc_stop_ep`.
- Dependencies: MMIO via `bdc_{readl,writel}`, command bit macros from `bdc.h`, optional debug dumps from `bdc_dbg.h`.
- Integration role: higher-level endpoint and UDC code call these wrappers instead of composing command words directly; this file is the only visible place translating hardware completion codes into Linux errors.
- Risks: commands are synchronous busy-waits in microsecond loops; `bdc_ep_clear_stall()` intentionally stalls non-ep0 endpoints before reset to restore sequence numbers; recovery relies on `bdc_notify_xfr()` after reset/clear-stall.
- Study notes: the important conceptual split is device commands (`DVC`, `DNC`, `FH`) vs endpoint commands (`EPC`, `EPO`, `BLA`).
