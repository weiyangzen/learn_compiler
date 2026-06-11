# Research: sources/bpf-next/tools/testing/selftests/kvm/Makefile

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/Makefile`
- Purpose: KVM selftests entry makefile with architecture gating.
- Important configuration: includes `scripts/subarch.include`, normalizes top-level `ARCH=x86_64` to `x86`, and includes `Makefile.kvm` only for supported architectures (`arm64 s390 riscv x86 x86_64 loongarch`).
- Dependencies/integration: build logic for real tests lives in `Makefile.kvm`; unsupported architectures get empty `all` and `clean` targets.
- Risks: architecture aliasing is deliberate and important for x86 users invoking from top-level selftests.
- Study notes: this file is strictly build routing, not test registration.
