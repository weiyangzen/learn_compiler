# Research: sources/bpf-next/MAINTAINERS

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/MAINTAINERS`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/MAINTAINERS/chunk-d182e3c967da-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/MAINTAINERS/chunk-d182e3c967da-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/MAINTAINERS/chunk-d182e3c967da-00003-of-00004_research.md` |
| 4 | 786432-904228 | `Docs/researches/chunks/sources/bpf-next/MAINTAINERS/chunk-d182e3c967da-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d182e3c967da-00001-of-00004`

## `sources/bpf-next/MAINTAINERS`

`MAINTAINERS` is declarative subsystem metadata, not executable code. This chunk includes the file’s schema documentation plus the early alphabetical entries, and it defines how patches/files are mapped to maintainers, reviewers, mailing lists, trees, and path/content match rules. The key field “symbols” are the entry tags themselves: `M`, `R`, `L`, `S`, `W`, `Q`, `B`, `C`, `P`, `T`, `F`, `X`, `N`, and `K`. The most important operational details in the header are: `F` is glob-based file matching, `X` excludes before `F` matches, `N` is regex path matching, and `K` is content-regex matching. The file explicitly documents a dependency on `scripts/get_maintainer.pl`, and notes different behavior between `F` and `N`: `N` matches additionally consult git history for signers, while `F` matches normally do not.

Within this visible chunk, the BPF-related integration surface is especially important for `bpf-next`: separate ownership exists for arch JIT backends (`arch/*/net/*` entries like ARM64, x86, riscv, etc.), core BPF implementation (`kernel/bpf/`, `include/linux/bpf*`, `include/uapi/linux/bpf*`, verifier, trampoline, dispatcher), BTF, CORE, tracing, LSM/security, ring buffer, iterator support, libbpf, bpftool, selftests, and networking-adjacent areas such as tc BPF and sockmap. This shows that the repository’s BPF workflow is intentionally split across subsystem boundaries rather than owned by a single maintainer block. The file also routes tooling and ABI-relevant artifacts such as `tools/bpf/`, `tools/lib/bpf/`, `tools/testing/selftests/bpf/`, `include/uapi/linux/bpf*`, and `kernel/bpf/disasm.*`, so it directly affects review paths for user-visible interfaces and binary/tooling compatibility work.

Main risks are metadata drift and match ambiguity. If path globs or regexes stop matching new files, patches may miss the right reviewers; overly broad `K`/`N` rules can over-notify unrelated parties; and overlapping subsystem definitions can make maintainer resolution sensitive to rule specificity. For BPF specifically, broad catchalls like `BPF [GENERAL]` and `BPF [MISC]` coexist with narrower entries, so contributors need to study the most precise path-based entry first, exactly as the file header instructs. Since this is only chunk 1 of 4, ownership conclusions must stay local to the visible entries and cannot assume later-file overrides or additional subsystem exceptions.

### Chunk 2: `chunk-d182e3c967da-00002-of-00004`

## `sources/bpf-next/MAINTAINERS` (chunk `d182e3c967da-00002-of-00004`)

**Purpose**  
This chunk is repository governance metadata, not executable code. It maps kernel subsystems, drivers, files, and documentation trees to maintainers, reviewers, mailing lists, status, and canonical source trees. In this slice, the dominant coverage is DRM/GPU, media, filesystems, memory management, I2C/I3C, Intel/Loongson/Marvell/Mediatek platform code, and many device-driver families.

**Important symbols / configuration shape**  
The important “API” here is the MAINTAINERS entry format itself. Visible tags include:
- `M:` maintainer, `R:` reviewer, `L:` mailing list
- `S:` support state such as `Maintained`, `Supported`, `Odd Fixes`, `Orphan`, `Obsolete`
- `T:` source tree, `W:` web page, `B:` bug tracker, `Q:` patchwork queue, `C:` chat
- `F:` file/path glob ownership
- `X:` exclusions from broader globs
- `K:` keyword matching, `N:` regex/name matching, `P:` process/profile docs

The most structurally important content is the `F:`/`X:`/`K:`/`N:` coverage rules. Broad umbrella entries such as `DRM DRIVERS`, `DRM DRIVERS AND MISC GPU PATCHES`, `FILESYSTEMS (VFS and infrastructure)`, `I2C SUBSYSTEM`, `MEMORY MANAGEMENT`, `KERNEL BUILD`, and `MEDIA INPUT INFRASTRUCTURE` coexist with narrower driver-specific entries. That layering is the key to how patch ownership is resolved.

**Dependencies / integration role**  
This file integrates with patch-routing and subsystem ownership workflows. The visible entry for `GET_MAINTAINER SCRIPT` strongly suggests this file is part of automated maintainer lookup. The many `F:` globs tie MAINTAINERS directly to repository layout, while `T:`/`L:`/`Q:` connect code paths to mailing-list and tree-based contribution flow. It also links documentation, UAPI headers, selftests, Rust bindings, and driver trees under common subsystem ownership, so it is part of ABI/process governance as much as code ownership.

**Risks**  
- Broad globs plus exclusions are easy to misread; e.g. DRM umbrella ownership is narrowed by many `X:` exclusions.
- `Orphan`, `Odd Fixes`, and `Obsolete` statuses are operational risk signals: code may exist but have weak review capacity or discouraged use.
- This is a partial chunk, so local precedence conflicts with entries outside this range cannot be resolved from the prompt alone.
- Some entries cover both implementation and UAPI/docs/tests; changing one area may require contacting maintainers who are not obvious from the code path alone.
- Keyword/regex-based matches (`K:`/`N:`) can route patches beyond simple pathname ownership.

**Study notes**  
- Treat this file as a routing index over the tree, not prose documentation.
- For any subsystem in this chunk, first identify the most specific matching entry, then check whether a broader umbrella entry also applies.
- The chunk shows that Linux ownership is often split across implementation, bindings, docs, UAPI, tests, and Rust wrappers; those are intentionally grouped in MAINTAINERS.
- High-value clusters in this slice are DRM, media, filesystem/VFS, MM, I2C/I3C, KVM, and architecture/platform support. These are broad integration surfaces and likely to affect review paths far beyond a single `.c` file.

### Chunk 3: `chunk-d182e3c967da-00003-of-00004`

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

### Chunk 4: `chunk-d182e3c967da-00004-of-00004`

## `sources/bpf-next/MAINTAINERS`

This chunk is maintainer-routing metadata, not executable code. Its purpose is to map subsystem names to people, mailing lists, tree URLs, status, and file-pattern ownership for a large swath of the kernel tree, here covering entries roughly from `STARFIVE...` through `THE REST`. In practice it tells patch tooling and contributors who should review changes in paths like `drivers/`, `arch/`, `Documentation/`, `include/`, `tools/testing/selftests/`, and various Rust bindings.

Important visible symbols/configuration are the field prefixes: `M` maintainer, `R` reviewer, `L` mailing list, `S` support state, `F` owned file/path glob, `X` exclude glob, `T` git tree, `W` website, `Q` patchwork queue, `B` bug tracker, `C` chat/contact, `P` process doc, `N` regex/name match, and `K` Kconfig/keyword match. The most consequential configuration is the large set of `F:` globs and occasional `X:` exclusions, because those define ownership boundaries consumed by maintainer-discovery workflows. The final catch-all entry, `THE REST`, with `F: *` and `F: */`, is the fallback when no narrower rule matches.

Dependencies and integration role are procedural rather than link-time: this file feeds contribution tooling such as maintainer lookup and patch routing, and it anchors review expectations for subsystem-specific documentation, ABI files, selftests, Rust interfaces, devicetree bindings, and driver code. Visible examples include ownership for tracing, XDP/AF_XDP, USB, VFIO, virtio/vhost, filesystems like XFS/UBIFS, and many vendor driver families, so edits in those trees depend on these patterns being accurate for correct reviewer selection.

Main risks are stale maintainer addresses, ambiguous or overly broad `F:` patterns, and ownership gaps signaled by `S: Orphan` or `S: Odd fixes`, which can slow review or misroute patches. Another risk is precedence confusion: a broad later rule like `THE REST` must not mask the need to understand more specific earlier subsystem entries. Study notes: treat this chunk as governance/configuration data; when researching a subsystem, first identify its nearest matching `F:`/`N:`/`K:` rule, then read the associated status and mailing list fields to understand expected review path and maintenance health.
