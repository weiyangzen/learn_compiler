# Research: sources/bpf-next/drivers/message/fusion/mptlan.h

Source group: `group-002282-702d2dff452a`
Grouped report: `Docs/researches/groups/group-002282-702d2dff452a_research.md`

## `sources/bpf-next/drivers/message/fusion/mptlan.h`
- Private header for the LAN-over-FC driver. It collects kernel networking includes, pulls in `mptbase.h`, and defines the compile-time constants and debug helpers used by `mptlan.c`.
- Important symbols/configuration: driver identity strings `LANAME`/`LANVER`; bucket and MTU tuning (`MPT_LAN_MAX_BUCKETS_OUT`, `MPT_LAN_BUCKET_THRESH`, `MPT_LAN_RX_COPYBREAK`, `MPT_LAN_MIN_MTU`, `MPT_LAN_MAX_MTU`, `MPT_LAN_MTU`); reset-resource flags; debug toggles `MPT_LAN_IO_DEBUG` and `MPT_LAN_DEBUG`.
- Helper macros: `dioprintk` and `dlprintk` compile to `printk` or `no_printk`; `NETDEV_PTR_TO_IOC_NAME_s` and `IOC_AND_NETDEV_NAMES_s_s` simplify log formatting by recovering `MPT_ADAPTER` from `netdev_priv`.
- Dependencies: explicitly predefines `MODULEAUTHOR` before including `mptbase.h` to override the shared default. It also depends on Linux FC networking types (`fcdevice.h`) rather than Ethernet helpers.
- Integration role: this header is the local configuration surface for `mptlan.c`; the constants directly shape queue/bucket sizing and interface MTU behavior.
- Risks/study notes: values here encode old RFC2625/IP-FC assumptions and hardware queue limits. `MPT_LAN_MAX_BUCKETS_OUT` and `MPT_TX_MAX_OUT_LIM` must stay aligned with firmware capability checks in the `.c` file. Debug macros are compile-time only, so field diagnostics depend on rebuild-time choices.
