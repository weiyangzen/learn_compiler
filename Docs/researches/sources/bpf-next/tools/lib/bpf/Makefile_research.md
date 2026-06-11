# Research: sources/bpf-next/tools/lib/bpf/Makefile

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/bpf/Makefile`
- Purpose: top-level build/install/check logic for `libbpf` static and shared libraries, generated helper defs, headers, and pkg-config metadata.
- Important symbols/config: derives `LIBBPF_VERSION` from `libbpf.map`; builds separate shared/static object dirs; generates `bpf_helper_defs.h` from `scripts/bpf_doc.py`; ABI checks `check_abi` and version consistency `check_version`; installs headers to `include/bpf`.
- Dependencies: tool build infrastructure, `readelf`, `grep/sed/awk`, `libelf`, `zlib`, kernel UAPI headers, `scripts/bpf_doc.py`.
- Integration role: canonical packaging/build definition for libbpf within the kernel tools tree.
- Risks: ABI/version checks depend on external tool output formats; build emits warnings if tools copy of UAPI headers diverges from kernel tree; many variables (`OUTPUT`, `srctree`, `building_out_of_srctree`) affect path resolution.
- Study notes: useful file for understanding how libbpf maintains symbol versioning discipline and dual static/shared builds from the same sources.
