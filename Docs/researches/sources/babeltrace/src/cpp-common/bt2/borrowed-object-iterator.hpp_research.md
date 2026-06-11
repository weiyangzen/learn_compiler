# Research: sources/babeltrace/src/cpp-common/bt2/borrowed-object-iterator.hpp

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/cpp-common/bt2/borrowed-object-iterator.hpp`
- Purpose: generic iterator for wrapper containers that expose borrowed libbabeltrace2 objects by index.
- Important symbols/configuration: `BorrowedObjectIterator<ContainerT>`, deduced `Object` type, prefix/postfix increment, equality requiring `container.isSame()`, dereference via `operator*`, and arrow access returning `BorrowedObjectProxy<Object>`.
- Dependencies/integration: depends on `common/assert.h` and `borrowed-object-proxy.hpp`; intended for wrapper container classes in the C++ bt2 layer.
- Risks/study notes: iterator equality is only meaningful for iterators over the same container; container type must supply both `operator[]` and `isSame()`.
