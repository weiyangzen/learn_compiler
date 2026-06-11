# Research: sources/bpf-next/arch/x86/kernel/cpu/microcode/amd_shas.c

Source group: `group-000926-ec4cfeef7ae5`
Grouped report: `Docs/researches/groups/group-000926-ec4cfeef7ae5_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/microcode/amd_shas.c`
Static trust-anchor table of `patch_id -> SHA256` digests used by AMD’s loader for entry-signature-era parts. Its only functional contract is “keep sorted,” because `verify_sha256_digest()` uses `bsearch()` over `phashes`. Integration is compile-time inclusion into `amd.c`, so any edit directly affects which microcode blobs are accepted. Risk is operational rather than algorithmic: stale, missing, or unsorted entries will reject valid updates or silently weaken expectations about patch provenance.
