# Research: sources/bpf-next/net/bridge/netfilter/ebt_log.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_log.c`
Purpose: legacy ebtables logging target that can either print directly to syslog in the historical ebtables format or delegate to nf_log.

Important symbols/configuration: `ebt_log_tg_check()` validates `EBT_LOG_MASK`, loglevel, and prefix termination; `ebt_log_packet()` formats Ethernet/IP/IPv6/ARP details under `ebt_log_lock`; `ebt_log_tg()` chooses between direct logging and `nf_log_packet()` when `EBT_LOG_NFLOG` is set.

Dependencies and integration: xtables target `"log"`; uses netfilter logging APIs, bridge-specific flags, and optional IPv6 logging guarded by `CONFIG_BRIDGE_EBT_IP6`.

Risks: direct printk-style logging is global and serialized, so it can be noisy and expensive; message formatting depends on partial packet parsing and may produce incomplete-header diagnostics.

Study notes: the explicit comment says backward compatibility prevents replacing this with the generic bridge logger behavior.
