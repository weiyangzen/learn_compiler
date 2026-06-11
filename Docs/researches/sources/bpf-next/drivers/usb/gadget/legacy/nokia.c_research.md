# Research: sources/bpf-next/drivers/usb/gadget/legacy/nokia.c

Source group: `group-003421-772ad4e913cd`
Grouped report: `Docs/researches/groups/group-003421-772ad4e913cd_research.md`

## `sources/bpf-next/drivers/usb/gadget/legacy/nokia.c`
- Purpose: composite gadget for Nokia N900 “PC-Suite Mode”, combining ACM, ECM, optional Phonet/OBEX, and mass storage across two power-profile configurations.
- Important symbols/config: hard-coded Nokia VID/PID/version; `fsg_mod_data` sets two removable LUNs and disables stalls; two configurations differ mainly in `bmAttributes`/`MaxPower`.
- Dependencies/integration: function instances come from `acm`, `ecm`, optional `phonet`, two `obex`, and `mass_storage`; `nokia_bind_config()` assembles one configuration and caches function pointers separately for config 1 vs config 2 so unbind can release both copies.
- Risks: very stateful global pointer set (`f_*_cfg1`, `f_*_cfg2`, `fi_*`) and partial-optional functions increase cleanup complexity; some missing functions are tolerated with debug logs, so runtime composition can vary; bind error recovery is long and fragile.
- Study notes: study `nokia_bind()` for instance creation/storage setup, then `nokia_bind_config()` for how one function instance can back multiple configuration-specific `usb_function` objects.
