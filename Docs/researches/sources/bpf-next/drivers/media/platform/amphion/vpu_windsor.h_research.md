# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_windsor.h

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_windsor.h`
Declaration header for the Windsor backend functions consumed by the generic Amphion interface layer. It exposes RPC init/log/system-config hooks, message/command translation, stream-buffer helpers, and encoder-parameter entry points. Dependencies are the shared Amphion types from `vpu_rpc.h`/codec headers. Study note: this is the concrete backend surface that likely gets assembled into a `vpu_iface_ops` instance in an unseen source file.
