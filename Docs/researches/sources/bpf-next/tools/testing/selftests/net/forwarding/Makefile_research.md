# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/Makefile

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/Makefile`
- Purpose: registers forwarding selftests, support files, generated programs, and shared includes with the selftests build system.
- Important symbols/configuration: `TEST_PROGS` lists all forwarding shell tests; `TEST_FILES` lists helper libraries/config; `TEST_GEN_PROGS := ipmr`; `TEST_INCLUDES` pulls in shared shell library snippets; final inclusion is `../../lib.mk`.
- Dependencies: kernel selftests build framework via `lib.mk`; the generated `ipmr` binary; all listed shell scripts and helper files.
- Integration role: this is the manifest for the forwarding sub-suite. Adding/removing tests or helper scripts here controls install/build packaging and test discovery.
- Risks: purely declarative but easy to break through stale filenames or omission from `TEST_FILES`/`TEST_PROGS`. Ordering here matters for what gets shipped as test assets.
- Study notes: useful as the index for the forwarding subtree; the neighboring scripts depend on helpers such as `forwarding/lib.sh` being shipped through `TEST_FILES`.
