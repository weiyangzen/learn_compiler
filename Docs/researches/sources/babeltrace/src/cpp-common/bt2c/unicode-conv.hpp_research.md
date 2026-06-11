# Research: sources/babeltrace/src/cpp-common/bt2c/unicode-conv.hpp

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/unicode-conv.hpp`
Purpose: declares the Unicode conversion API and documents its usage contract.

Important symbols/configuration: public API is four methods, `utf8FromUtf16Be/Le()` and `utf8FromUtf32Be/Le()`. Private `_justDoIt()` centralizes conversion. State includes a child `Logger`, four `GIConv` handles, and `_mBuf`.

Dependencies: `<glib.h>`, `logging.hpp`, and `aliases.hpp` for `ConstBytes`.

Integration role: header-level façade exposing a consistent Babeltrace-native conversion primitive with explicit error semantics and lifetime rules.

Risks: the contract is easy to misuse because `ConstBytes` points into internal mutable storage; precondition says `data.data()` must be non-null; docs explicitly require libbabeltrace2 context because errors append to thread-local cause state.

Study notes: the Doxygen comments are strong enough to treat this as an ABI/behavioral contract, especially around non-thread-safety and returned-buffer lifetime.
