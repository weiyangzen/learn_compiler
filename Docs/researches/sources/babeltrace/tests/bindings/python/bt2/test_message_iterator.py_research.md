# Research: sources/babeltrace/tests/bindings/python/bt2/test_message_iterator.py

Source group: `group-000039-328eebae62e9`
Grouped report: `Docs/researches/groups/group-000039-328eebae62e9_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_message_iterator.py`
- Purpose and role: lifecycle and capability tests for `_UserMessageIterator`, including initialization context, upstream iterator creation from filters/sinks, config object typing, `can_seek_forward`, iterator finalization, message reuse, Python-error translation into `bt2._Error`, and seeking APIs (`seek_beginning`, `seek_ns_from_origin`).
- Risks and study notes: `_setup_seek_test()` and `_can_seek_ns_from_origin_test()` document pairing requirements for `_user_can_*`/`_user_seek_*` hooks and fallback capability logic; the `TryAgain` and reference-cycle tests are specifically guarding Python/C lifetime and refcount bugs, not just functional correctness.
