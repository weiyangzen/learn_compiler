# Research: sources/bpf-next/include/net/nfc/nfc.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/nfc/nfc.h`
- Purpose: common NFC subsystem header defining device/target abstractions, generic driver ops, secure-element interfaces, and helper APIs.
- Important symbols: `struct nfc_ops`, `struct nfc_dev`, `struct nfc_target`, `struct nfc_se`, callback typedefs `data_exchange_cb_t` and `se_io_cb_t`. Helpers include device allocation/registration, general bytes helpers, target discovery/loss APIs, and vendor command reply builders.
- Dependencies: Linux NFC UAPI, device model, skbuff, rfkill, generic netlink info.
- Integration role: this is the base object model used by digital, HCI, and NCI stacks; lower-level stacks wrap an `nfc_dev` and expose standard operations upward to user space.
- Risks/study notes: vendor command reply helpers assume use inside a vendor `doit()` path; `nfc_dev` embeds many mutable runtime flags and active-target pointers, so driver callbacks must cooperate with core state transitions.
