# Research: sources/bpf-next/include/linux/keyboard.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/keyboard.h`
- Purpose: small kernel keyboard notifier interface layered on top of the UAPI keyboard definitions.
- Important symbols/config: exports global keymaps (`key_maps`, `plain_map`) and `struct keyboard_notifier_param`, which carries VC pointer, press/release state, shift mask, LED state, and a value that may be keycode/unicode/keysym.
- Integration role: notifier clients register through `register_keyboard_notifier()` / `unregister_keyboard_notifier()` to observe keyboard events emitted elsewhere in the console/input stack.
- Risks/study notes: `struct vc_data` is referenced but not declared here, so consumers rely on surrounding include order. The `value` field is polymorphic and requires caller knowledge of the notifier event context.
