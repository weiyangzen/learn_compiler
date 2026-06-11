# Research: sources/bcc/src/cc/export/footer.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/export/footer.h`
Purpose: emits the ELF license section that the kernel BPF loader expects. Important symbols are `BPF_LICENSE`, `_LICENSE`, and `char _license[] BCC_SEC("license") = _LICENSE;`; default license is `GPL` unless user code defines `BPF_LICENSE`. Dependency: requires `BCC_SEC` to already exist, so it is paired with `helpers.h`. Integration role: `BFrontendAction::DoMiscWorkAround()` appends `#include <bcc/footer.h>` to rewritten source so every compiled program gets a license section. Risk: command-line `-DBPF_LICENSE=...` is explicitly blocked elsewhere, so license customization must happen in source.
