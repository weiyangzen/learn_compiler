# Research: sources/cmake/Utilities/cmcppdap/src/jsoncpp_json_serializer.cpp

## Purpose
This file implements the `JsonCpp` backend for the generic `Serializer`/`Deserializer` interfaces.

## Important APIs/Data Structures
- `JsonCppDeserializer`
  - constructors from text or `Json::Value*`
  - primitive/object/any overloads
  - `count()`, `array()`, `field()`
  - `parse()` helper using `Json::CharReaderBuilder`
- `JsonCppSerializer`
  - constructors around owned or borrowed `Json::Value`
  - primitive/object/any overloads
  - `array()`, `object()`, `remove()`, `dump()`
- Uses `NullDeserializer::instance` for missing fields.

## Control Flow
1. Text input is parsed into a `Json::Value`; parse failure aborts the process to preserve the library's no-exception contract.
2. Primitive deserializers validate the current JSON node type before assigning a DAP wrapper.
3. `deserialize(any*)` selects among JSON booleans, integers, real numbers, strings, objects, arrays, and null.
4. Missing object fields call callbacks with `NullDeserializer::instance`, which lets optional-field decoding treat absence as empty.
5. Serializer methods write directly into the referenced `Json::Value`; object-field callbacks remove keys if the nested serializer was marked `removed`.

## Dependencies
- `jsoncpp_json_serializer.h`
- `null_json_serializer.h`
- `<cm3p/json/json.h>`, `<cstdlib>`, `<memory>`

## Integration Points
- Selected through [json_serializer.h](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer.h) when `CPPDAP_JSON_JSONCPP` is defined.
- Works with `TypeInfo`-driven reflection from `protocol.h` and custom structs.

## Risks
- Parse failure uses `std::abort()`, which is safe from exceptions but harsh for embedding applications.
- Type distinctions rely on JsonCpp APIs such as explicit `realValue` checks to avoid treating integers as doubles; regressions here would silently change `dap::any` types.
- `serialize(any)` falls back to raw `TypeInfo` serialization for nested custom values, so bad `any` metadata can still produce runtime failure.

## Test/Build Signals
- Covered indirectly by [json_serializer_test.cpp](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcppdap/src/json_serializer_test.cpp) when the JsonCpp backend is selected at build time.
