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
