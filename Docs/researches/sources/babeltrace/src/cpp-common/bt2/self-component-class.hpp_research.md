# Research: sources/babeltrace/src/cpp-common/bt2/self-component-class.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/self-component-class.hpp`
- Purpose: borrowed wrapper for `bt_self_component_class` and the source/filter/sink-specific self component class pointers.
- Important symbols: `SelfComponentClass`, overloads from `bt_self_component_class_source/filter/sink*`, metadata accessors `name()`, `description()`, `help()`.
- Dependencies/integration: used in bridge code and plugin developer APIs when component-class callbacks need self introspection.
- Risks/study notes: conversion is one-way to the common self component class; the class only exposes metadata, not registration/mutation behavior.
