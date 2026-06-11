# Research: sources/bpf-next/net/bluetooth/msft.h

Source group: `group-004036-4877eefddf33`
Grouped report: `Docs/researches/groups/group-004036-4877eefddf33_research.md`

## `sources/bpf-next/net/bluetooth/msft.h`
Purpose: feature-bit definitions and build-time gated API surface for the MSFT vendor extension support.

Important symbols/configuration:
- Feature masks `MSFT_FEATURE_MASK_*` define bits returned by the vendor “supported features” command.
- Under `CONFIG_BT_MSFTEXT`, exposes monitor/query/lifecycle helpers.
- Otherwise provides stub inline implementations returning `false`, `0`, or `-EOPNOTSUPP`.

Dependencies/integration:
- Consumed by higher Bluetooth core code that wants optional MSFT support without scattered `#ifdef`s.
- Requires `struct hci_dev`, `struct adv_monitor`, `struct sk_buff`, `struct hci_request`.

Risks:
- `msft_req_add_set_filter_enable()` is declared in the enabled branch but not visible in this source subset; integration depends on its definition elsewhere.
- Stubbed behavior means callers must correctly handle `-EOPNOTSUPP` and “feature absent” semantics.

Study notes:
- This header is a classic kernel optional-feature shim: same API regardless of config, but no-op stubs when disabled.
