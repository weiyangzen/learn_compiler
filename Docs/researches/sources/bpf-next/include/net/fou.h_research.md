# Research: sources/bpf-next/include/net/fou.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/fou.h`
- Purpose: public interface for Foo-over-UDP and GUE encapsulation helpers.
- Important symbols: header-length helpers (`fou_encap_hlen()`, `gue_encap_hlen()`), builders (`__fou_build_header()`, `__gue_build_header()`), and `register_fou_bpf()`.
- Dependencies/integration: depends on tunnel metadata (`ip_tunnels.h`), GUE format (`gue.h`), UDP, skbs, and flow types; intended for tunnel transmit paths that prepend UDP-based encapsulation.
- Risks/study notes: only prototypes are visible here; the split between FOU and GUE suggests shared caller paths with encapsulation-specific header builders.
