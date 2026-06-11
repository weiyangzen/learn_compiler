# Research: sources/bpf-next/tools/include/linux/btf_ids.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/btf_ids.h`
- BTF ID declaration machinery for tools builds that may include copied kernel tracing/network code. Under `CONFIG_DEBUG_INFO_BTF`, it uses inline assembly to place zero-filled placeholders into `.BTF_ids` for later resolution by `resolve_btfids`; otherwise it falls back to dummy arrays/structs.
- Important symbols: `BTF_ID`, `BTF_ID_LIST`, `BTF_SET_START/END`, `struct btf_id_set`, and the enum blocks for socket/tracing type IDs.
- Risks/study notes: this is tightly coupled to the external `resolve_btfids` tool and section layout conventions. It is build-system ABI, not runtime logic.
