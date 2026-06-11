# Research: sources/bpf-next/arch/powerpc/include/asm/nohash/kup-booke.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/nohash/kup-booke.h`
- Purpose: KUAP support for BookE via the PID register.
- Important symbols/config: `__kuap_lock`, save/restore helpers, user access begin/end wrappers with `isync`, and `__bad_kuap_fault()` classification.
- Dependencies/integration: coupled to thread PID state (`current->thread.pid`), entry/exit code, and MMU feature patching. It is the BookE counterpart to the 8xx KUAP header.
- Risks/study notes: KUAP state is represented by whether PID is zero/nonzero, so any path that manipulates PID for other reasons needs careful auditing.
