# Research: sources/bpf-next/drivers/usb/chipidea/ci_hdrc_imx.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_imx.h`
- Purpose: i.MX usbmisc data schema and function prototypes used by the i.MX glue.
- Important symbols: `struct imx_usbmisc_data` fields for overcurrent polarity, ULPI/HSIC, extcon-driven ID/VBUS, PHY tuning values, and available role.
- Dependencies/integration: shared contract between `ci_hdrc_imx.c` and the external usbmisc implementation.
- Risks/study notes: many fields mirror DT-derived policy rather than live hardware state; the `ext_id`/`ext_vbus` flags show how glue communicates external connector ownership to usbmisc.
