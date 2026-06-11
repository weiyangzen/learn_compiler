# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/btc.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/btc.h`
Purpose: tiny header for Bluetooth coexistence C2H bookkeeping.

Important symbols/configuration:
- `struct bt_coexist_c2h_info` tracks whether a BT C2H message was seen and whether it should be parsed.

Dependencies: includes shared rtlwifi types and `hal_bt_coexist.h`.

Integration role: part of the BT coexistence state model, likely embedded in a larger rtlwifi BT/coexist structure from unseen headers.

Risks:
- Very little local context; semantics of `no_parse_c2h` and `has_c2h` depend on external code.
- Thin wrapper suggests the actual coexist ABI is spread across several headers.

Study notes: this header is mostly a breadcrumb to the wider BT coexistence subsystem.
