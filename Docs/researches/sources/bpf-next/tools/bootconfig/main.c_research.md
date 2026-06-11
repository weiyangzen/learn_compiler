# Research: sources/bpf-next/tools/bootconfig/main.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bootconfig/main.c`
- Purpose: CLI for inspecting, applying, and removing bootconfig blobs either as standalone bootconfig text files or as trailers appended to initrd/initramfs images.
- Important symbols: `BOOTCONFIG_FOOTER_SIZE` models the on-disk trailer layout `[size][csum][magic]`; `load_xbc_from_initrd()` validates trailer magic, little-endian size/checksum, and parses the extracted config with `xbc_init()`; `apply_xbc()` appends aligned config data plus footer; `delete_xbc()` truncates an existing appended config; `show_xbc()` auto-detects initrd-with-footer vs small plain bootconfig file.
- Presentation logic: `xbc_show_compact_tree()` reconstructs nested dotted keys into brace form, while `xbc_show_list()` prints flattened `key = value` lines. `xbc_show_value()` chooses `'` or `"` depending on embedded quotes.
- Dependencies: libc/POSIX I/O, `<linux/bootconfig.h>`, and the XBC parser/runtime (`xbc_*` APIs such as `xbc_init`, `xbc_calc_checksum`, tree traversal macros, checksum/info helpers).
- Integration role: this is the core binary consumed directly by users and indirectly by the shell helpers in `scripts/xbc.sh`, `bconf2ftrace.sh`, and tests.
- Risks/study notes: `load_xbc_fd()` assumes a single `read()` returns the requested size and does not retry short reads; several success paths return without freeing intermediate buffers on later parse/checksum failures unless caller cleans up; rollback in `apply_xbc()` handles partial writes, but corruption is still possible if `ftruncate()` rollback fails.
