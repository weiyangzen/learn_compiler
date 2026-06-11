# Research: sources/bcc/src/lua/bcc/vendor/middleclass.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bcc/vendor/middleclass.lua`
Purpose: vendored object system implementing classes, inheritance, mixins, class/static methods, instance allocation, and `isInstanceOf`/`isSubclassOf`.

Important symbols/configuration: `middleclass.class(name, super)` is the main entry point. Internals revolve around `__instanceDict`, `__declaredMethods`, subclass propagation, and `_createIndexWrapper` for preserving inherited `__index` behavior. Default mixin provides `allocate`, `new`, `subclass`, and `include`.

Dependencies/integration: standalone; used via global `class` set by `helpers.lua`. Many Lua files in this subset rely on its `ClassName = class("Name")` pattern.

Risks: metatable-heavy design means debugging method lookup can be nontrivial. Because declared methods propagate to subclasses unless overridden, runtime method replacement affects descendants.

Study notes: `static` is a separate table, but the class object’s metatable exposes it transparently. Understanding `__call` on class objects explains why `Class(...)` invokes `initialize`.
