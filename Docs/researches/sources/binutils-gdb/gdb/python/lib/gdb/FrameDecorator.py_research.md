# Research: sources/binutils-gdb/gdb/python/lib/gdb/FrameDecorator.py

Source group: `group-000339-c6ebf5ec7e8a`
Grouped report: `Docs/researches/groups/group-000339-c6ebf5ec7e8a_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/FrameDecorator.py`
Purpose: Python-side frame decoration helpers used by frame filters and DAP-style consumers.

Important symbols/configuration: `_FrameDecoratorBase` delegates to either a `gdb.Frame` or another decorator; `FrameDecorator` customizes `filename`; `DAPFrameDecorator` changes filename/local handling for DAP; `SymValueWrapper` carries `(frame, symbol)` so `read_var` works for nested scopes; `FrameVars` enumerates locals/args, optionally following static links.

Dependencies/integration: built on the `gdb` Python API (`Frame`, SALs, symbol blocks, frame types, shared-library lookup). It underpins frame filter output rather than core unwinding.

Risks: many methods rely on dynamic duck-typing (`hasattr`) rather than strict interfaces; nested/static-link handling is nuanced; arguments intentionally wrap with `frame=None`, so `value()` is unavailable there unless another layer supplies it.

Study notes: `_FrameDecoratorBase` is the key abstraction. `FrameVars.fetch_frame_locals` has the most semantic detail, especially around static links and artificial symbols.
