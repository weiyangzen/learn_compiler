# Research: sources/bpf-next/drivers/gpu/drm/ci/kunit.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/kunit.yml`
- Purpose: GitLab CI KUnit job definitions for arm32, arm64, and x86_64.
- Important symbols/config: `.kunit-packages` installs LLVM stack; `.kunit-base` runs `drivers/gpu/drm/ci/kunit.sh`; per-arch jobs extend build templates and add matching QEMU system packages.
- Dependencies/integration/risk/study notes: depends on build templates for arch variables and on KUnit shell wrapper; role is the KUnit stage layer; risk is duplication across arches and no per-arch config customization beyond QEMU package choice.
