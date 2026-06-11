# Research: sources/bpf-next/net/bluetooth/hci_codec.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/hci_codec.c`
- Purpose: Reads controller-supported codec and codec-capability information via HCI commands and stores results in `hdev->local_codecs`.
- Important symbols: `hci_read_supported_codecs`, `hci_read_supported_codecs_v2`, `hci_codec_list_clear`, internal `hci_read_codec_capabilities`, `hci_codec_list_add`.
- Dependencies: synchronous HCI command helpers, codec-related HCI response structs, `struct codec_list` and `hdev->local_codecs` defined elsewhere.
- Integration role: Populates controller audio capability metadata for later use by higher Bluetooth audio/control paths.
- Risks: Parsing is heavily length-dependent and manually advances through flex-array payloads; malformed controller responses are dropped silently except for high-level command failure logs. Capability enumeration loops over transport bitmasks and can add entries without caps if the capability command is unsupported.
- Study notes: Standard codecs and vendor codecs are handled separately; vendor codecs use `id == 0xFF` plus `cid`/`vid`. Capability data is stored verbatim after a small metadata header.
