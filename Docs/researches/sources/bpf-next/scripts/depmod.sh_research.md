# Research: sources/bpf-next/scripts/depmod.sh

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/depmod.sh`
- Purpose: wrapper around `depmod` used during `modules_install`.
- Important symbols/config: requires one `KERNELRELEASE`; respects `DEPMOD` override and `INSTALL_MOD_PATH`; builds arguments as `-ae -F "${objtree}/System.map"`.
- Dependencies/integration: expects `objtree` and `System.map` from the kernel build; extends `PATH` with `/sbin` for legacy environments.
- Risks: silently skips depmod when `System.map` is missing or `depmod` is unavailable, which avoids hard failure but can mask incomplete installs.
- Study notes: exits via `exec`, so the wrapper does not continue after launching `depmod`.
