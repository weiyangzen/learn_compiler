# Research: sources/bpf-next/include/uapi/linux/keyboard.h

Source group: `group-003873-c35de0fbba2e`
Grouped report: `Docs/researches/groups/group-003873-c35de0fbba2e_research.md`

## `sources/bpf-next/include/uapi/linux/keyboard.h`
Purpose: symbolic keymap vocabulary for Linux console keyboard translation. Important symbols: modifier indices (`KG_*`), key type system (`KT_*`), encoding macros `K/KTYP/KVAL`, and the very large set of symbolic key values (`K_F*`, `K_SHIFT`, dead keys, braille keys, CSI keys, etc.). Dependencies/integration: includes `<linux/wait.h>` only for wider console header dependencies; used with `kd.h` ioctls to inspect/set console keymaps. Risks/study notes: numeric values are ABI-relevant for keymap tables; the huge macro set is data-like, so study patterns rather than every symbol individually.
