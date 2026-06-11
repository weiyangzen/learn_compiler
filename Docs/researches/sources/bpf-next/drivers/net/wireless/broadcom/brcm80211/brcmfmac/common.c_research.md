# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.c

Source group: `group-002784-69226edd91b6`
Grouped report: `Docs/researches/groups/group-002784-69226edd91b6_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.c`
- Purpose: module-level common initialization and pre-init firmware setup, including module parameters, platform data hookup, blob downloads, MAC selection, revision discovery, and driver entry/exit.
- Important symbols: module params such as `txglomsz`, `debug`, `feature_disable`, `alternative_fw_path`, `roamoff`, `iapp`; `brcmf_c_preinit_dcmds()` performs most firmware-side setup; blob helpers `brcmf_c_process_clm_blob()`, `brcmf_c_process_txcap_blob()`, and `brcmf_c_process_cal_blob()` stream firmware assets via chunked `iovar` downloads.
- Dependencies: uses firmware I/O helpers from `fwil.*`, bus blob retrieval (`brcmf_bus_get_blob`), platform/DMI/OF/ACPI probing from `of.h` and `common.h`, chip naming from `chip.h`, and core init/exit from `core.c`.
- Integration role: bridges static module configuration and per-device runtime behavior. It initializes global firmware path policy and populates per-device `brcmf_mp_device` settings that later influence attach, feature gating, bus behavior, and firmware file selection.
- Risks/study notes: `brcmf_c_preinit_dcmds()` is long and sequencing-sensitive; failures after partial setup return immediately. The default-MAC replacement logic protects against template NVRAM collisions but changes device identity. Blob download status is partly firmware-defined and converted to generic `-EIO`, which can hide firmware-specific causes.
