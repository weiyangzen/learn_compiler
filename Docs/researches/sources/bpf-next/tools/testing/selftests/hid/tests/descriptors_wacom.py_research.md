# Research: sources/bpf-next/tools/testing/selftests/hid/tests/descriptors_wacom.py

Source group: `group-004618-28872b2874be`
Grouped report: `Docs/researches/groups/group-004618-28872b2874be_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/tests/descriptors_wacom.py`
- Purpose: provides canned raw HID report descriptors for specific Wacom tablet models/firmware revisions used by HID selftests. The file is data-only; there are no test functions or parser helpers here.
- Important symbols: `wacom_pth660_v145`, `wacom_pth860_v145`, and `wacom_pth460_v105` are full byte arrays; `wacom_pth660_v150` and `wacom_pth860_v150` are derived by copying the `v145` arrays and patching one byte.
- Configuration details: the version bump comments are explicit: report ID `20`, usage `1014h`, report count changes from `13` to `15`, implemented by index patching (`[0x2CB]` for `pth660`, `[0x2CA]` for `pth860`).
- Dependencies/integration: only Python built-ins are used (`list.copy()`); these descriptors are clearly intended to be imported by other HID tests that need realistic tablet descriptors, including intentionally imperfect ones.
- Risks: the single-byte offset patches are brittle because they depend on exact array layout; many comments mark descriptor errata, so consumers must expect malformed-but-realistic descriptors; the huge literals are hard to review and easy to desynchronize from the annotated meaning.
- Study notes: the descriptors mix standard desktop/button usages with large vendor pages (`0xFF0D`), many report IDs, and both `Input` and `Feature` items. The file is best read as fixture data representing parser edge cases and firmware-version diffs, not as executable logic.
