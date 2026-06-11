# Research: sources/bpf-next/include/trace/events/handshake.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/handshake.h`
- Purpose: tracepoints for kernel handshake offload/request lifecycle and TLS record/alert visibility.
- Important symbols/config: enum export helpers for TLS record content types and alert levels/descriptions; event classes for request lifecycle, fd-based netlink commands, errors, and alert emission/reception; `tls_contenttype`, `tls_alert_send`, `tls_alert_recv` print socket endpoint addresses.
- Dependencies/integration: depends on handshake request objects, sockets, TLS protocol constants, and `net_probe_common.h` address-storage helpers. It spans both handshake request management and TLS record observation.
- Risks/study notes: network-namespace inode is recorded but not printed in most formats; address capture assumes inet/TLS socket context; symbolic TLS enums are part of user-facing trace readability and must track protocol constant additions. Study request lifecycle traces first, then netlink control events, then TLS content/alert observability.
