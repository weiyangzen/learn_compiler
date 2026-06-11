# Research: sources/bpf-next/net/nfc/nfc.h

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/nfc/nfc.h`
Purpose: local internal header for the NFC stack subset shown here. Important symbols: `struct nfc_protocol`, `struct nfc_rawsock`, `struct nfc_sock_list`, target mode constants, device iterator helpers, and the exported prototypes for LLCP, raw sockets, generic netlink, polling, DEP link, target activation, data exchange, and secure-element control. Dependencies/integration: bridges generic `net/nfc/nfc.h` types with internal modules such as `rawsock.c`, `netlink.c`, and unspecified core device code; iterator wrappers hide `nfc_class` walking and provide uniform `nfc_get_device()`/`nfc_put_device()` usage. Risks/study notes: this file is mostly contract surface; the key thing to study is ownership semantics implied by the inline helpers and the separation between public NFC types and local stack-private APIs.
