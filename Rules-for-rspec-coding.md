# Rspec coding Rules

* Should be use be_falsey when expect false

```ruby
# Bad
expect(subject).to be false
expect(subject).to be_falsy

# Good
expect(subject).to be_falsey
```

* Should be use be_truthy when expect true
```ruby
# Bad
expect(subject).to be true

# Good
expect(subject).to be_truthy
```

* When expect nil
```ruby
# Bad
expect(@page.upper_content).to be nil

# Good
expect(@page.upper_content).to be_nil
```

* Should use inline when there is only one line in `it` block
```
# Bad
it do
  expect(subject).to be_nil
end

# Good
it { expect(subject).to be_nil }
```
