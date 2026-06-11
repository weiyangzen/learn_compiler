# Research: sources/bpf-next/arch/alpha/boot/Makefile

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/boot/Makefile`
- Purpose: builds Alpha bootloader artifacts and post-processes kernel/boot stubs into SRM/BOOTP-compatible images.
- Important symbols/config: `hostprogs := tools/mkbb tools/objstrip`, outputs `vmlinux.gz`, `bootimage`, `bootpfile`, `bootpzfile`, generated size headers `ksize.h`/`kzsize.h`, `OBJSTRIP`, `LDFLAGS_boot*`, `OBJ_bootlx/bootph/bootpzh`.
- Dependencies: consumes top-level `vmlinux`, `LIBS_Y`, `STRIP`, `gzip`, host helper tools, and optional `INITRD`.
- Integration role: assembles small bootloader executables, strips them to raw payloads, concatenates them with kernel payloads, and produces media-/protocol-specific boot images.
- Risks: uses shell `ls -l | awk '{print $5}'` for image sizes, which is simple but brittle; boot headers and image concatenation rely on exact binary sizes/layouts. `INITRD` is a build-time append, not a generic install mechanism.
- Study notes: image flow is `vmlinux` -> stripped/raw -> size headers -> bootloader-linked stubs -> concatenated final artifacts.
