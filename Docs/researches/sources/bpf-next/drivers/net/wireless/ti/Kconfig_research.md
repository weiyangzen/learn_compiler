# Research: sources/bpf-next/drivers/net/wireless/ti/Kconfig

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/Kconfig`
Purpose: top-level TI wireless vendor menu in Kconfig.

Important symbols/configuration: `config WLAN_VENDOR_TI` gates TI wireless options and defaults to `y`; it sources sub-Kconfigs for `wl1251`, `wl12xx`, `wl18xx`, and finally `wlcore`, with a note that `wlcore` stays last for automatic dependencies.

Dependencies: standard kernel Kconfig structure and the TI driver subdirectories.

Integration role: provides the vendor grouping that exposes TI wireless drivers in kernel configuration.

Risks: ordering matters for dependency resolution, explicitly for `wlcore`.

Study notes: this file is purely configuration topology; the noteworthy detail is that `wlcore` is intentionally sourced last.
