# Research: sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_wireless.c

Source group: `group-002671-6a699aae842a`
Grouped report: `Docs/researches/groups/group-002671-6a699aae842a_research.md`

## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_wireless.c`
- Purpose: PS3 Gelic wireless extension layer, exposing the hypervisor “Eurus” WLAN command/event interface as a second `net_device` plus legacy Wireless Extensions ioctls.
- Important symbols: `gelic_eurus_sync_cmd()` serializes firmware commands through a workqueue and completion; `gelic_wl_start_scan()/scan_complete_event()` own BSS discovery; `gelic_wl_assoc_worker()/associate_bss()` implement scan-select-configure-associate; `gelic_wl_interrupt()` consumes wireless-specific interrupt bits from the shared Gelic IRQ path.
- Dependencies: shared Gelic core (`gelic_card_up/down`, common xmit/multicast/timeout ops), PS3 LV1 WLAN control calls, wireless extensions (`iw_handler`, scan/auth/encode ioctls), and security/IE parsing helpers defined locally.
- Integration role: `gelic_wl_driver_probe()` allocates/registers a wireless netdev only when firmware and VLAN configuration indicate wireless capability; it extends the shared IRQ mask so commands/events work even if the Ethernet interface is down.
- Risks visible here: command execution can block indefinitely on `wl->cmd_done_intr` if the completion interrupt is lost; `gelic_wl_set_encode()` contains an unreachable `if (!flags && index_specified)` branch inside `if (flags & IW_ENCODE_NOKEY)`; WPA/WPA2 selection depends on incomplete firmware scan metadata and contains several “default cipher” fallbacks; disconnect handling intentionally skips locking in one path, so association state is not uniformly synchronized.
- Study notes: scan results are cached in a reusable list with aging; IE handling has two modes, either synthesizing WPA/RSN IEs from compact firmware security bits or passing through parsed firmware IE blobs; association is entirely firmware-driven, with Linux mostly selecting parameters and waiting for completions/events.
