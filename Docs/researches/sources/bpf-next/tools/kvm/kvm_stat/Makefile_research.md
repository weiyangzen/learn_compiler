# Research: sources/bpf-next/tools/kvm/kvm_stat/Makefile

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/kvm/kvm_stat/Makefile`
- Purpose: build/install rules for the `kvm_stat` manpage and script installation.
- Important symbols/config: includes shared tool make fragments; `MAN1=kvm_stat.1`; `A2X` discovery via `get-executable`; targets `man`, `install-man`, `install-tools`, `install`.
- Dependencies: `../../scripts/Makefile.include`, `../../scripts/utilities.mak`, external `a2x`/asciidoc, `install`.
- Integration role: packaging layer for the `tools/kvm/kvm_stat` utility rather than code compilation.
- Risks: build fails hard if `a2x` is absent; `install-tools` copies a file named `kvm_stat` and expects `$(TARGET)` to be meaningful from outer context.
- Study notes: this Makefile only generates docs and installs an existing executable/script.
