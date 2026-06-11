# Research: sources/bpf-next/drivers/usb/atm/cxacru.c

Source group: `group-003397-2040a6d3d30d`
Grouped report: `Docs/researches/groups/group-003397-2040a6d3d30d_research.md`

## `sources/bpf-next/drivers/usb/atm/cxacru.c`
- Purpose: Conexant AccessRunner USB ADSL modem driver built on `usbatm`, including firmware upload, control-channel protocol, polling, and extensive sysfs status/config exposure.
- Important symbols: `struct cxacru_data`, CM/FW request enums, `cxacru_cm()`, `cxacru_cm_get_array()`, `cxacru_fw()`, `cxacru_heavy_init()`, `cxacru_bind()/unbind()`, `cxacru_poll_status()`, macro-generated sysfs attributes.
- Dependencies/integration: depends on `usbatm` callbacks (`bind`, `heavy_init`, `atm_start`, `unbind`), firmware loader (`cxacru-fw.bin`, optional `cxacru-bp.bin`), USB URBs/completions, delayed work for line/card polling, and ATM core for line state signalling.
- Risks/study notes: command transport is packetized into fixed 64-byte control frames with explicit timeout/unlink logic; firmware/boot-ROM patch paths are device-type specific; polling and ADSL state transitions are mutex-coordinated but still state-heavy; sysfs write paths (`adsl_state`, `adsl_config`) are privileged and directly drive modem behavior.
