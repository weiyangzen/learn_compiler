## `sources/bpf-next/MAINTAINERS`

Purpose: this is a declarative ownership map for Linux kernel subsystems, not executable code. The visible chunk spans many subsystem stanzas from memory management through architecture, drivers, networking, PCI, security, sound, SPI, and more. Each stanza binds people, lists, status, trees, and path/keyword matchers to a named area.

Important symbols/configuration:
- `M`, `R`: maintainers and reviewers.
- `L`: mailing lists.
- `S`: support status such as `Maintained`, `Supported`, `Odd Fixes`, `Orphan`.
- `W`, `Q`, `C`, `B`, `P`, `T`: web pages, patchwork/bug tracker, chat, process docs, and preferred git trees.
- `F`: file/path globs that assign ownership.
- `X`: explicit exclusions from broader path rules.
- `K`: regex-style keyword matchers.
- `N`: filename regex matchers.
This chunk shows both narrow stanzas (`mm/oom_kill.c`, `drivers/power/reset/qemu-virt-ctrl.c`) and very broad umbrellas (`net/`, `drivers/pci/`, `rust/`, `drivers/spi/`).

Dependencies and integration role:
- The file depends on repo path stability and naming conventions; the `F`/`X`/`K`/`N` selectors are only useful if files and symbols keep matching.
- It integrates with patch-routing and review workflows by mapping changed files or keywords to responsible maintainers/lists.
- Overlapping stanzas are deliberate: e.g. broad umbrellas like `NETWORKING [GENERAL]`, `PCI SUBSYSTEM`, `RUST`, `SOUND`, and `SPI SUBSYSTEM` coexist with narrower feature or vendor entries.

Risks:
- This chunk starts mid-record (`rnel.org>`), so the first stanza is incomplete and should not be interpreted in isolation.
- Overlap is heavy, especially in networking, PCI, MM, and vendor trees; ownership resolution may produce multiple maintainers/lists.
- `Orphan` and `Odd Fixes` entries signal weaker stewardship and potentially slower review.
- Path-glob ownership is brittle when files move or when new code lands outside expected directories.
- Keyword-based rules (`K:`) can be broad and may match unrelated changes.

Study notes:
- Read this as routing metadata, not architecture documentation.
- The highest-signal fields for code research are `F`/`X`/`K`/`N`, because they define which source areas belong to each subsystem.
- Broad subsystem entries in this chunk include `MEMORY MANAGEMENT`, `NETWORKING`, `PCI`, `RUST`, `SOUND`, `SPI`, `SECURITY`, `RISC-V`, `S390`; vendor-specific stanzas then refine ownership inside those trees.
- If tracing responsibility for a file, prefer the most specific matching stanza, then note any broader umbrella entries that also match.
