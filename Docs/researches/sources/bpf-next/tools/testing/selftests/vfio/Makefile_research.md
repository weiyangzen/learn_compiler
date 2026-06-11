# Research: sources/bpf-next/tools/testing/selftests/vfio/Makefile

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vfio/Makefile`
Purpose: top-level build logic for VFIO selftests and the shared `libvfio` support library. Important configuration: arch gate restricts builds to `aarch64/arm64/x86_64`, defines test binaries and helper scripts, includes `lib/libvfio.mk`, adds `-pthread`, dependency generation (`-MD`), and a custom link rule against `$(LIBVFIO_O)`. Integration role: ties together C tests, bash helpers, and the reusable device/IOMMU library. Risks/study notes: unsupported architectures silently fall back to empty `lib.mk` inclusion, so missing binaries can be intentional.
