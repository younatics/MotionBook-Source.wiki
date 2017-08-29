### 1. Submodule https://github.com/younatics/MotionBook.git
`git submodule add https://github.com/younatics/MotionBook.git git/`

### 2. Add Github Personal access token
Github Personal settings -> Personal access tokens -> Generate new token
Edit `user` and `token` in `NetworkManager.swift`

```Swift
class NetworkManager: NSObject {
    let user = "younatics"
    let token = "b908fde1073fb488eeee32b9213c0542b410876a"
}
```

### 3. Pod install
`pod install`